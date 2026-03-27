# ECC 專案分析：如何規範與擴展 Claude Code 能力

> 本文件整理 `everything-claude-code`（ECC）在「能力治理」與「能力擴展」上的核心工程技巧，聚焦可落地的架構方法。

## 一、核心定位

ECC 不是一組零散配置，而是一個 **AI agent harness 的效能與治理系統**：

- 以 agents / skills / commands 作為能力抽象層。
- 以 hooks 作為 runtime 治理層。
- 以 state store + CI 驗證作為可觀測與可維護層。

## 二、規範能力（Governance）技巧

### 1) 規範即文件（Policy as Code）

透過 `AGENTS.md` 定義統一工作模型：

- Agent-First、TDD、Security-First、Immutability、Plan Before Execute。
- 指定何種任務必須委派哪類 agent（planner / security-reviewer / code-reviewer 等）。

這讓團隊行為從「個人習慣」變成「共享規約」。

### 2) 事件驅動 Hook Pipeline

使用 `hooks/hooks.json` 在全生命週期埋入策略：

- PreToolUse：命令前檢查（含 no-verify 防護、MCP 健康檢查）。
- PostToolUse：品質與治理後處理（format/typecheck/quality gate/governance capture）。
- SessionStart / Stop / SessionEnd：狀態載入、會話收尾、成本與評估追蹤。

重點在於：治理發生於 runtime，不依賴人工自覺。

### 3) 中介層統一執行（Hook Middleware）

`run-with-flags.js` 扮演 hook gateway：

- 先做 hook enable/disable 判斷，再執行目標腳本。
- 有 path traversal 防護，避免越界執行。
- 同時相容新式 `run()` hook 與 legacy 子進程 hook。

這種中介層設計降低耦合，也使治理策略可重用。

### 4) 分級策略控制（Runtime Profiles）

`hook-flags.js` 提供兩個關鍵開關：

- `ECC_HOOK_PROFILE=minimal|standard|strict`
- `ECC_DISABLED_HOOKS=...`

可以在不同團隊成熟度/場景做漸進治理（灰度開啟、故障隔離）。

### 5) 安全治理嵌入流程

在規範層明確要求：

- 無硬編碼 secrets。
- 輸入驗證、XSS/SQLi/CSRF 防護。
- 敏感變更前需安全審查。

搭配 governance hooks 形成「政策 + 執行」雙保險。

## 三、擴展能力（Scaling）技巧

### 1) 三層能力模型：Agent / Skill / Command

- **Agent**：角色化專家（規劃、審查、修錯等）。
- **Skill**：工作流知識封裝（可累積、可演進）。
- **Command**：使用者入口（可組合、易發現）。

三層解耦讓能力擴展更穩定：新增能力不必改整體架構。

### 2) Selective Install（模組化安裝）

安裝流程採 plan/apply 分離：

- `install-plan.js`：解析 profile/module/component，產生可檢視計畫。
- `install-apply.js`：依計畫執行，支援 dry-run / JSON 輸出。

這提供了可預測、可審核、可漸進部署的能力交付模式。

### 3) 狀態層：從檔案走向結構化資料

透過 SQLite state store 與遷移機制管理：

- `sessions`
- `skill_runs`
- `skill_versions`
- `decisions`
- `install_state`
- `governance_events`

這使 ECC 從「只能執行」升級為「可回溯、可衡量、可優化」。

### 4) 驗證驅動維護（Validation-Driven Maintenance）

CI 先跑內容驗證器，再跑測試與 coverage 門檻：

- 驗證 agents / commands / rules / skills / hooks / manifests。
- 強制 80%+ 覆蓋率。

這種機制特別適合「文件 + 腳本 +規則」混合型專案，避免內容漂移。

### 5) MCP 生態擴展

`mcp-configs/mcp-servers.json` 提供多種 MCP 範本（GitHub、Context7、Exa、Playwright...），並定義環境變數占位、啟用數量建議。

這使 Claude Code 的能力邊界從單模型推理，擴展到工具網路協作。

## 四、可複用的落地藍圖

若要在你的專案複製 ECC 思路，可從以下最小集合開始：

1. 建立根層 `AGENTS.md`（原則 + 任務分工矩陣）。
2. 先實作 3 類 hooks（PreToolUse / PostToolUse / Stop）。
3. 做一個 `run-with-flags` 中介器 + profile 開關。
4. 將安裝流程拆成 `plan` 與 `apply`。
5. 導入最小 state store（三張表：sessions / install_state / governance_events）。
6. 在 CI 加入內容驗證器 + coverage gate。

## 五、總結

ECC 的關鍵不在「提示詞寫得漂亮」，而在於它把 Claude Code 能力工程化為：

- **可規範**（有政策、有執行點、有開關）
- **可擴展**（模組化安裝、多代理分工、MCP 外掛）
- **可演進**（狀態持久化、指標化、驗證驅動）

本質上，它是一個把 AI coding workflow 轉成可治理系統的參考實作。
