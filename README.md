# AIFlow

一套**單檔即插即用**的 Spec-Driven AI 協作工作流。

只要將本專案中的 [`AGENTS.md`](./AGENTS.md) 複製到任何新專案（或既有專案）的根目錄，AI Agent 在新對話開始時便會自動偵測狀態、啟動務實共創的需求訪談，並依循「討論 → 規格 → 設計與任務拆解 → 實作與驗證」的四階段流程推進開發。

---

## 快速開始

1. 將 [`AGENTS.md`](./AGENTS.md) 下載或複製到目標專案的根目錄：

```bash
curl -fsSL https://raw.githubusercontent.com/Polumk/AIFlow/main/AGENTS.md -o AGENTS.md
```

2. 使用支援 `AGENTS.md` 的 AI Coding 工具開啟該專案，直接輸入「開始」或描述你的想法。
3. AI 偵測到專案尚無 `docs/STATE.md`，就會自動進入 **Phase 0：需求訪談**，以每輪 2～4 題（附推薦選項）快速收斂需求。

> **工具相容提示**：Codex、Cursor、Antigravity 等工具會自動讀取 `AGENTS.md`；若使用 **Claude Code**，可在專案根目錄執行 `ln -s AGENTS.md CLAUDE.md`（或新增只含一行 `@AGENTS.md` 的 `CLAUDE.md`），即可共用同一份規範。

---

## 核心特色

- **單檔自我引導（Self-Bootstrapping）**：不需預先建立任何模板或資料夾，放進 `AGENTS.md` 即可自動長出狀態檔與規格目錄。
- **跨工具通用**：以 `AGENTS.md` 作為單一真相來源（SSOT），所有指令皆採純文字 `@command`，不綁定特定 IDE。
- **硬門檻與先規格後實作（Spec-First）**：進入 Phase 3 前禁止寫業務程式碼；每個階段皆須經人工明確核准才能推進，實作中若發現規格漏洞必先停下同步更新規格（No Silent Drift）。
- **多 Feature 編號演進**：每個功能獨立存放於 `docs/specs/<NNN>-<slug>/`，並透過 `docs/STATE.md` 繼承技術棧與專案慣例。
- **人機與多 Agent 分工護欄**：明確劃分人機決策邊界，並內建 Subagent 協作規範（單一總控維護 `STATE.md`、唯讀調研分流、互斥檔案白名單平行實作）。
- **內建 Token 節省機制**：按需讀取（Lazy Loading）、寫檔後不覆誦全文、局部 diff 修改、增量驗證，並支援階段結算與 `@compact` 方便開新對話無損接續。

---

## 四階段工作流

| 階段 | 目標 | 產出 | 過關門檻（Gate） |
| :--- | :--- | :--- | :--- |
| **Phase 0：Discuss** | 1～3 輪訪談收斂問題、目標、Non-Goals 與限制 | 需求對齊摘要 → 自動建立 `docs/STATE.md` | 確認目標與範圍無誤 |
| **Phase 1：Spec** | 定義 **What & Why**、邊界條件與可測驗收標準（`AC-*`） | `docs/specs/<NNN>-<slug>/spec.md` | Open Questions 歸零且核准規格 |
| **Phase 2：Plan & Tasks** | 定義 **How**、介面契約、異動清單與原子任務 | `plan.md`、`tasks.md` | 核准設計與任務順序 |
| **Phase 3：Implement & Verify** | 依 `tasks.md` 自動逐項實作、驗證並更新進度 | 程式碼、測試、逐條對應 `AC-*` 驗收報告 | 確認驗收通過，標記 `DONE` |

> **小修快速通道（`@fast`）**：針對 ≤ 3 個檔案的 Bugfix、文案或樣式微調，先輸出 3 行迷你計畫確認後即可直接修改與驗證；若涉及架構或資料模型異動會自動提醒升級回標準流程。

---

## 執行後自動建立的目錄結構

```text
<your-project>/
├── AGENTS.md                 # 唯一需要放入的規範檔
└── docs/                     # 由 AI 依流程自動建立與維護
    ├── STATE.md              # 總控狀態檔（專案概覽、技術慣例、Active Feature、歷史索引）
    └── specs/
        ├── 001-mvp/          # 第一個功能（3 檔制）
        │   ├── spec.md       # What & Why + AC-* 驗收標準
        │   ├── plan.md       # How 技術設計與驗證策略
        │   └── tasks.md      # 任務清單與勾選進度
        └── 002-auth/         # 後續功能依編號遞增
```

---

## 常用指令

> 若所在編輯器輸入 `@` 會觸發附加檔案選單，可改用 `/指令` 或直接輸入純文字指令名（如 `status`、`next`、`fast`）。

| 指令 | 作用 |
| :--- | :--- |
| `@status` | 查看目前 Active Feature、所在 Phase、進度與待確認事項 |
| `@next` | 檢查目前階段門檻，通過則推進至下一階段 |
| `@phase <discuss\|spec\|plan\|implement>` | 切換或退回至指定階段 |
| `@new <功能名稱>` | 開啟下一個編號 Feature（如 `002-xxx`）並進入 Phase 0 |
| `@revise` | 規格修訂模式：先更新 `spec.md` / `plan.md`，再將受影響任務退回 `[ ]`（或補新任務）重驗 |
| `@fast` | 小型改動快速通道（3 行迷你計畫確認後直接實作與驗證） |
| `@compact` | 將目前共識與進度濃縮寫入 `docs/STATE.md`，方便立刻開新對話省 Token |
