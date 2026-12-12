# Harness Starter Kit（骨架工具包）

**🌐 語言：** [한국어 — 原文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [ไทย](README.th.md) · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-Hans.md) · **繁體中文**

📖 從零搭建這套結構（記憶、鉤子與復盤）的免費書 → [遊戲策劃實務即用的 AI · Claude Code 活用法](https://github.com/eremes81/game-design-ai-practice-zh-hant)

🧭 作者實際在用的完整駕馭系統（Claude Code · Codex · Gemini CLI · Grok Build）→ [personal-harness-kit](https://github.com/eremes81/personal-harness-kit/blob/main/README.zh-Hant.md)

<!-- translator-note -->
> **譯註** — 本指南由韓文 [README.md](README.md) 在 AI 輔助下翻譯而成。韓文原文保留在本儲存庫中，程式碼、路徑與數字均未改動。
> 本工具包是韓文書籍 [『직장인을 위한 AI 업무 설계의 기술』](https://www.yes24.com/product/goods/196815993)（Hanbit Media，韓文）的配套程式碼，因此工具包內部的內容全部維持韓文，包括 `2장/` … `13장/` 這樣的資料夾名稱（每章一個存放可執行程式碼的資料夾；장 = 「章」）、範例記憶、`CLAUDE.md`、程式碼註解以及腳本輸出的訊息。
>
> - **範例提示詞維持韓文。** 只有當提示詞中出現某筆記憶 `keywords:` 行裡的詞時，這筆記憶才會被調出；而範例記憶只有韓文關鍵字，所以請照原樣輸入韓文句子。若想用中文提問，請在清單中加入中文詞，例如 `keywords: [회고, 주간, 돌아보기, 한 주, 정리, 復盤]`，然後說「重新產生 manifest」。比對方式是一般的文字搜尋，因此任何語言都適用。
> - **回答語言。** `CLAUDE.md` 的基本規則中寫有 `언어: 한국어 기본`（「語言：預設韓語」）。請把這一行改成你使用的語言，然後說「重新產生 manifest」，`AGENTS.md` 和 `GEMINI.md` 也會隨之更新。
> - 若本頁與韓文原文不一致，以韓文原文為準。
<!-- /translator-note -->

> 本書附錄。一個**下載後用 AI 程式設計代理開啟整個資料夾即可執行**的最小驅動框架（harness）。
> 說明以 Claude Code 為準，但**同一個資料夾在 OpenAI Codex · Gemini CLI · Grok Build 中也能原樣執行**（§6）。
> 它是把「隨用隨問」的聊天機器人，變成**記得你的規則並自動套用的同事**的
> 最小骨架。

用一句話概括本工具包的作用：**每次你對 AI 說話時，它都會自動找出與目前對話相關的你的規則、決定和回饋，
並先告訴 AI。**

---

## 0. 需要準備的東西

| 準備項目 | 原因 | 確認方法 |
|--------|------|-----------|
| **AI 程式設計代理** — Claude Code（預設），或 OpenAI Codex · Gemini CLI · Grok Build | 用來開啟這個資料夾的工具 | 啟動應用程式 → 開啟這個資料夾（Claude Code 以外的工具見 §6） |
| **Python 3**（3.8 以上） | 鉤子（hook）和腳本都以 Python 撰寫 | 問 AI：「有安裝 Python 嗎？」 |

> 如果沒有 Python，對 Claude Code 說「幫我安裝 Python」，它就會一步步引導你。
> （在 Windows 上從 [python.org] 安裝時，關鍵是勾選「Add to PATH」。）

---

## 1. 安裝（3 個步驟，5 分鐘）

1. 把**整個資料夾**放到你想放的位置。（例如 `문서\내-하네스\`，即「文件\我的驅動框架」）
2. 開啟 **Claude Code 桌面應用程式** → **把這個資料夾選為工作資料夾**。
3. 在第一次對話中這樣說：
   > 「讀一下這個資料夾裡的 CLAUDE.md，檢查驅動框架是否正常運作。」

就這麼簡單。這個資料夾裡有 `.claude/settings.json`，
所以**開啟資料夾的那一刻，記憶自動注入鉤子就會啟用。**

---

## 2. 確認運作（30 秒）

這樣問 Claude：

> 「이번 주 회고 좀 도와줄래?」（「能幫我做一下本週復盤嗎？」）

如果 `memory/decisions/주간회고-금요일오후.md` 這條規則被自動帶入，
而且 Claude **事先知道**「我們約定每週五下午記錄在 `retro/weekly/` 裡」再作答，就代表成功了。

> 如果不行：對 Claude 說「重新產生 manifest」，然後再試一次。
> （內部會執行 `python scripts/build_manifest.py`。）
>
> 想更仔細地檢查，就說 **「執行工具包自我檢查」** → `python scripts/kit_selfcheck.py`。
> 它會一次檢查語法、設定、鉤子的實際運作（4 種代理的約定）、公開關卡、文件目錄等 10 項，並以 ✅/❌ 顯示結果。

---

## 3. 變成你自己的

### (1) 填寫 CLAUDE.md
把 `CLAUDE.md` 中 `[[대괄호]]`（雙方括號）的部分（姓名、職責、工作內容）換成你自己的。
也可以直接對 Claude 說「依照我的情況填寫 CLAUDE.md」。

### (2) 把自己的規則加為記憶
每當出現反覆用到的個人規則，就對 Claude 說：
> 「新增一筆規則記憶——郵件要在 24 小時內回覆，這條規則。」

這樣 `memory/rules/` 中就會產生新檔案，manifest 也會更新，
之後在相關對話中它就會自動浮現。

### (3) 刪除範例記憶
熟悉之後，刪除或修改 `memory/` 中的 3 個範例（報告、復盤、說明）。
刪除後，只要說一句「重新產生 manifest」即可。

---

## 4. 資料夾說明

```
harness-starter-kit/
├─ README.md               ← （本檔案的韓文原文）
├─ CLAUDE.md               ← 工作階段開始時 AI 自動讀取的指南（原件）
├─ AGENTS.md · GEMINI.md   ← CLAUDE.md 的自動副本（供 Codex·Grok / Gemini 讀取，請勿直接修改）
├─ .claude/
│  ├─ settings.json        ← 開啟資料夾即啟用鉤子的設定（Claude Code · Grok Build）
│  └─ hooks/
│     ├─ inject_memory.py  ← 自動注入相關記憶的鉤子（核心引擎，四種代理共用）
│     └─ retro_check.py    ← 工作階段開始時，若復盤積壓則提醒（循環工程）
├─ .codex/hooks.json       ← 把同一個鉤子接到 OpenAI Codex
├─ .gemini/settings.json   ← 把同一個鉤子接到 Gemini CLI
├─ memory/                 ← 我的規則、決定、回饋、概念
│  ├─ rules/ decisions/ feedback/ concepts/
│  └─ _jit_manifest.json   ← 鉤子讀取的索引（自動產生）
├─ team_memory/            ← （選用）團隊使用時：共用規則 + 每位成員的空間
│  ├─ shared/              ← 團隊共同規則（僅在取得共識後修改）
│  ├─ atoms/               ← 團隊共用記憶（與個人記憶一起自動注入）
│  └─ <이름>/              ← 每位成員（이름 = 姓名）的協作風格、筆記、復盤
├─ governance/             ← （選用）穩定與擴展階段：成本防護 + 決策追蹤
│  ├─ cost/prices.json     ← 單價表（直接依官方價目表填寫）
│  └─ decisions/           ← 決策卡（owner·rationale·反向追蹤）
├─ scripts/
│  ├─ build_manifest.py    ← 掃描記憶並重新產生索引（個人 + 團隊）
│  ├─ new_memory.py        ← 新增一筆記憶
│  ├─ price_check.py       ← 計算呼叫成本（成本防護）
│  ├─ decision_track.py    ← 記錄決策卡、反向追蹤影響
│  ├─ sync_agent_docs.py   ← 同步 CLAUDE.md → AGENTS.md·GEMINI.md 副本（自動呼叫）
│  └─ kit_selfcheck.py     ← 完整性與可攜性自我檢查 10 項（拿到手是否能原樣執行？）
└─ retro/                  ← 每日、每週復盤（循環的燃料）
```

> **一個人使用**時可以忽略 `team_memory/`。**多人使用**時再啟用這一層。
> 詳細說明見 `team_memory/README.md`。

---

## 5. 為什麼這樣設計（原理）

- **CLAUDE.md** = 只放始終需要的最少脈絡（我是誰）。自動載入。
- **記憶 + 鉤子** = 其餘內容「只在相關時」才取出。不浪費 token，重點也不會被淹沒。
- **復盤循環** = 把反覆出現的教訓升級為規則 → 之後自動套用 → 驅動框架會自己成長。

這三者咬合在一起，聊天機器人就會從**每次都像初次見面的工具**，
變成**記得昨天的你的同事**。

---

## 6. 在其他 AI 代理中使用（Codex · Gemini CLI · Grok Build）

鉤子引擎（`.claude/hooks/*.py`）只有**一套**。四種工具都遵循「把提示詞以 JSON 形式傳給 stdin，
把 stdout 中的 `hookSpecificOutput.additionalContext` 附加為脈絡」這一**相同約定**，
因此各工具之間不同的**只有連線設定檔和指令檔的名稱**。直接開啟資料夾即可。

| 工具 | 讀取的指令檔 | 鉤子連線設定 | 首次需要做的事 |
|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | `.claude/settings.json` | 開啟資料夾 → 完成 |
| **OpenAI Codex**（CLI·應用程式） | `AGENTS.md` | `.codex/hooks.json` | 在工具包根目錄執行 `codex` → 對「是否信任此專案的鉤子？」選擇核准 |
| **Gemini CLI** | `GEMINI.md` | `.gemini/settings.json`（只有事件名稱是 `BeforeAgent`） | 在工具包根目錄執行 `gemini` |
| **Grok Build**（xAI） | `AGENTS.md` | **直接讀取 `.claude/settings.json`**（官方相容） | 執行 `grok` → 用 `/hooks-trust` 核准專案鉤子 |
| Cursor 等讀取 `AGENTS.md` 的工具 | `AGENTS.md` | （鉤子需依工具個別設定） | 只有指令自動生效，記憶注入需手動 |

- `AGENTS.md` · `GEMINI.md` 是 `CLAUDE.md` 的**自動副本**。修改時只改 `CLAUDE.md`，
  再執行「重新產生 manifest」（= `python scripts/build_manifest.py`），副本就會同步。
- 鉤子指令會先嘗試 `python`，找不到時再用 `python3` 重試（為 macOS/Linux 準備）。
- Codex 以開啟工作階段的資料夾為基準執行鉤子指令，所以請**在工具包根目錄**開啟。
- 無論哪種工具，確認方法都一樣：「이번 주 회고 좀 도와줄래?」→ 若週五下午的規則先浮現，就代表成功。
- 實測驗證（2026-09-05）：`kit_selfcheck.py` 依四種工具官方文件中的約定製作 4 種輸入，放進實際的鉤子中確認。
  Claude Code 是作者實際使用的環境，其餘三種是依約定進行的驗證。若工具一方的約定有所變更，請修改此表。

---

## 7. 授權 · 公開前的注意事項

- 本工具包的程式碼和文件採用 **MIT 授權**（見 `LICENSE` 檔案）。可以自由使用、修改和分享。
- 範例內容可以自由改寫使用。
- **公開（git push）前的檢查**：務必確認 `memory/` 和 `retro/` 中沒有混入個人資料或公司機密。
  這個工具包處理的是「我的記憶」，所以在記憶裡寫下什麼，就決定了公開的範圍。

---

## 8. 擴充（Obsidian · Notion 等）

記憶本來就是 **Markdown + 標籤（frontmatter）+ `[[링크]]`（連結）** 的形式，因此和筆記應用程式很契合。
不過，不同工具的連接方式各不相同。

### Obsidian — 把資料夾當作儲存庫開啟即可

在 Obsidian 中對 `memory/` 資料夾使用 **「以資料夾開啟儲存庫」**（Open folder as vault），就能原樣開啟。不需要轉換。
卡片之間的 `[[링크]]` 連結會直接顯示在關係圖中，你可以親眼看到自己的知識是如何彼此連結的。

> ⚠️ **只靠 Obsidian 無法執行自動注入。** 執行鉤子的是 AI 代理，而不是 Obsidian。
> 正確的組合是 **「用 Obsidian 檢視 · 用代理執行」**，也就是從兩邊開啟同一個資料夾。

> ⚠️ 用 Obsidian 的屬性（Properties）編輯器修改標籤時，`keywords: [a, b]` 可能會
> 被改寫成多行清單。修改後請執行一次 **「重新產生 manifest」**。

### Notion 及其他網頁工具 — 只做「拉取」，不要在鉤子裡呼叫

Notion 不在檔案裡，而在 API 的另一端。**不要在鉤子裡呼叫 API。**
鉤子在你每次說話時都會執行，一旦中間隔著網路就會變慢；服務一停，**所有輸入都會跟著停下。**

建議的形式是**單向拉取**。

```
Notion 等外部工具  ──(偶爾執行的腳本)──▶  memory/*.md  ──(鉤子維持原樣)──▶  AI
```

這樣鉤子一行都不用改，外部工具只是**存放原件的地方**，不會成為執行時的相依對象。
API 金鑰不要寫在程式碼裡，請放在環境變數中（確認 `.gitignore` — §7）。

### 不建議的做法

- **雙向同步** — 雙方會為哪邊是最新的而衝突，一旦出錯，記憶就會被刪除。
- **在鉤子內進行網路呼叫** — 理由同上。
- **下載自動安裝腳本後直接執行** — 這與本工具包所教的「公開前檢查」相違背。
  收到的檔案應當是能開啟閱讀的形式。
