# Deep Think Skills

> [English](README.md) | 中文

這個專案提供兩個 opencode skills，用於在需要深度推理的任務上，強制 agent 執行多輪嚴謹思考後再產出答案:

- **deep-coding** — 軟體工程任務的深度推理
- **deep-think** — 研究與分析任務的深度推理

兩者都是「meta-skill」—— 治理 agent **如何思考**，而非產出特定檔案類型。

---

## 兩個 Skill 的目的

### `deep-coding`

針對軟體工程任務(修 bug、實作功能、重構、API/系統設計、技術選型、效能優化)，在動手改 code 前先執行:

1. **Frame & Decompose** — 重新陳述需求、讀受影響的檔案與測試、驗證對 framework/API 行為的假設、拆解子問題
2. **Deepen & Challenge** — 套用 8 個 lens(5 Core: correctness/edge cases、side effects、error handling、observability、test coverage;3 Situational: security、performance、backward compatibility)，挑選真正相關的套用
3. **Reflect & Consolidate** — 記錄這輪真正學到什麼、剩餘邏輯薄弱處、信念校準
4. **Decision** — Continue 或 STOP，直到 STOP 條件多項成立才產出 code change

**Red lines**：不假造反方論點、不把推測當事實、不假設未驗證的 library 行為、不宣稱未實際驗證的改動「work」。

### `deep-think`

針對分析、研究、寫作任務(研究、調查、評估、比較、規劃、診斷、策略、評論、綜合、解釋、報告/essay/memo)，在給出答案前先執行:

1. **First Principles Frame & Decompose** — 找出基本原理、重新陳述問題、辨識任務型別、拆解子問題、提出工作假設
2. **Deepen & Challenge** — 套用 7 個 lens(adversarial、causal/structural、comparative、temporal、stakeholder、analogical、boundary-condition)，挑選最相關的套用
3. **Reflect & Consolidate** — 同 deep-coding
4. **Decision** — Continue 或 STOP，直到 STOP 條件多項成立才產出答案

**Red lines**：不假造反方論點、不把推測當事實。

---

## 使用時機

這兩個 skill **不應該在每個任務都觸發** —— 它們是為真正需要深度推理的場景設計的。預設 off，只在使用者明示時才載入。

### 適合 `deep-coding`

- 修一個你不熟悉 codebase 的 tricky bug
- 設計新 API、新系統、schema 變更、migration 路徑
- Multi-file 重構、跨模組改動
- Security-sensitive 的改動(auth、input handling、data boundary)
- 需要評估多種設計方案的權衡
- 對 framework 行為不確定，需要驗證假設

### 不適合 `deep-coding`(直接做就好)

- 一行 typo 修正
- 已知 pattern 的 boilerplate
- 你已經很熟、沒有未知假設的小改動

### 適合 `deep-think`

- 多個合理答案相互競爭的研究問題
- 評估/比較多個選項並給建議
- 戰略、規劃、架構層面的決策
- 症狀模糊、需要 root cause 推理的診斷
- 涉及多方 stakeholder、長期後果的問題

### 不適合 `deep-think`(直接答就好)

- 事實查詢帶明確答案
- 簡單解釋
- 你已經有定見且不需要嚴謹論證

---

## 命名與觸發對照

|               | Coding 變體                        | Research 變體              |
| ------------- | -------------------------------- | ------------------------ |
| Skill name    | `deep-coding`                    | `deep-think`             |
| 觸發關鍵詞         | "deep coding"                    | "deep think"             |
| Slash command | `/deep-coding <task>`            | `/deep-think <question>` |
| 適用 host       | opencode(及 Claude-compatible 路徑) | 同左                       |

---

## 安裝方法

### 前置條件

- 已安裝 opencode
- 工作目錄內已備妥這些檔案:
  - `deep-coding/SKILL.md`
  - `deep-think/SKILL.md`
  - `commands/deep-coding.md`
  - `commands/deep-think.md`

### 安裝範圍一:全域(所有專案可用)

全域安裝後，這兩個 skill 與 slash command 會在你所有 opencode session 都可用，不論所在專案。

opencode 官方支援多個全域 discovery 路徑，**任選其一即可**(放多個路徑會造成內容重複與漂移風險，不建議)。skill 路徑與對應的 command 路徑如下:

| 路徑類型        | Skill 放這                                                | Command 放這                                          |
| ----------- | ------------------------------------------------------- | --------------------------------------------------- |
| opencode 專屬 | `%USERPROFILE%\.config\opencode\skills\<name>\SKILL.md` | `%USERPROFILE%\.config\opencode\commands\<name>.md` |
| Claude 兼容   | `%USERPROFILE%\.claude\skills\<name>\SKILL.md`          | `%USERPROFILE%\.claude\commands\<name>.md`          |
| Agent 兼容    | `%USERPROFILE%\.agents\skills\<name>\SKILL.md`          | `%USERPROFILE%\.agents\commands\<name>.md`          |

Windows 上 `%USERPROFILE%` 通常就是 `C:\Users\<你的使用者名稱>`。

選哪個的考量:

- 想跨 agent 兼容性最大化 → 用 `.agents\`(opencode 確定讀;其他 host 是否也讀需個別查證)
- 只用 opencode，想要 opencode 專屬路徑 → 用 `.config\opencode\`
- 同時用 Claude Code，想跟它共用 → 用 `.claude\`

安裝步驟:

1. 從上表選一個路徑類型，找到對應的目錄。若該目錄還不存在，先建立 `skills` 與 `commands` 兩個子資料夾。
2. 把工作目錄裡的整包 skill 仿造原結構放進去:
   - `deep-coding\SKILL.md` → `<選定路徑>\skills\deep-coding\SKILL.md`
   - `deep-think\SKILL.md` → `<選定路徑>\skills\deep-think\SKILL.md`
   - `commands\deep-coding.md` → `<選定路徑>\commands\deep-coding.md`
   - `commands\deep-think.md` → `<選定路徑>\commands\deep-think.md`
3. 注意 skill 必須放在以 skill 名稱命名的資料夾裡(`skills\deep-coding\SKILL.md`)，不能直接把 `SKILL.md` 丟在 `skills\` 根目錄，否則 opencode 不會發現。
4. 完成後重啟 opencode(或開新 session)，到任何專案用 `/` 叫出命令列表，應該能看到 `deep-coding` 與 `deep-think`。

### 安裝範圍二:專案範圍(僅該專案可用)

只讓特定專案使用這兩個 skill。適合不想污染全域、或想讓不同專案用不同觸發設定的情況。

opencode 在專案層也支援多個 discovery 路徑，**任選其一**即可:

| 路徑類型        | Skill 放這                                | Command 放這                          |
| ----------- | --------------------------------------- | ----------------------------------- |
| opencode 專屬 | `<專案>\.opencode\skills\<name>\SKILL.md` | `<專案>\.opencode\commands\<name>.md` |
| Claude 兼容   | `<專案>\.claude\skills\<name>\SKILL.md`   | `<專案>\.claude\commands\<name>.md`   |
| Agent 兼容    | `<專案>\.agents\skills\<name>\SKILL.md`   | `<專案>\.agents\commands\<name>.md`   |

選擇考量同全域:跨 agent 兼容選 `.agents\`，只用 opencode 選 `.opencode\`，跟 Claude Code 共用選 `.claude\`。

安裝步驟:

1. 進到你的專案根目錄，從上表選一個路徑類型。
2. 在專案根目錄下建立對應的資料夾(如 `.opencode\`)，裡面再建立 `skills` 與 `commands` 兩個子資料夾(若還沒有的話)。
3. 把工作目錄的檔案放進去，結構與全域相同:
   - `deep-coding\SKILL.md` → `<專案>\<選定>\skills\deep-coding\SKILL.md`
   - `deep-think\SKILL.md` → `<專案>\<選定>\skills\deep-think\SKILL.md`
   - `commands\deep-coding.md` → `<專案>\<選定>\commands\deep-coding.md`
   - `commands\deep-think.md` → `<專案>\<選定>\commands\deep-think.md`
4. opencode 會從當前工作目錄往上搜尋到 git worktree 根，自動發現專案層級的 skill 與 command。
5. 如果專案本身是 git repo，可把該資料夾加入版控讓團隊共用；否則加進 `.gitignore` 只留在本機。

### 驗證安裝

1. 啟動 opencode
2. 在 TUI 輸入 `/` —— 應該看到 `deep-coding` 與 `deep-think` 出現在命令清單
3. 或輸入 `/help` 確認兩個 skill 出現在可用 skills 列表

---

## 使用方法

### 方式一:Slash Command(推薦)

在 opencode TUI 直接輸入:

```
/deep-coding 修 auth 模組的 token refresh race condition
```

或:

```
/deep-think 評估從 Redux 遷移到 Zustand 的取捨
```

`<task>` 或 `<question>` 會被替換進 prompt template，opencode 會展開為「載入對應 skill 並執行其完整 multi-round protocol」的指令送給 agent。

### 方式二:訊息中明示關鍵詞

在一般對話訊息中明確包含觸發詞，agent 會基於 skill description gating 自動載入:

> 「deep coding 一下這個 PR 的 race condition」

或:

> 「deep think 一下我們該不該把 monolith 拆 microservice」

關鍵詞可在訊息任何位置出現;agent 辨識到 "deep coding" 或 "deep think" 後載入對應 skill。

### 不會觸發的情況

- 訊息完全沒出現 "deep coding" 或 "deep think"
- 出現近似但非觸發詞，例如「deep code」(不是 coding)、「deep thinking」(不是 think)
- 沒用 slash command 且關鍵詞未出現

這是 A 模式 gating 的刻意設計 —— 預設 off，使用者沒明示就不介入 agent 常規流程，避免在日常任務上浪費 token 與打擾節奏。

---

## 檔案清單

```
Deep Think/
├── README.md                  # 英文說明(連結至中文版)
├── README.zh-TW.md            # 中文說明(本檔)
├── deep-coding/
│   └── SKILL.md               # skill 本體(name=deep-coding)
├── deep-think/
│   └── SKILL.md               # skill 本體(name=deep-think)
└── commands/
    ├── deep-coding.md         # /deep-coding slash command
    └── deep-think.md          # /deep-think slash command
```
