# Harness Starter Kit（骨架工具包）

**🌐 语言：** [한국어 — 原文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [ไทย](README.th.md) · [Bahasa Indonesia](README.id.md) · **简体中文** · [繁體中文](README.zh-Hant.md)

📖 从零搭建这套结构（记忆、钩子与复盘）的免费书 → [游戏策划实务即用的 AI · Claude Code 活用法](https://github.com/eremes81/game-design-ai-practice-zh-hans)

🧭 作者实际在用的完整驾驭系统（Claude Code · Codex · Gemini CLI · Grok Build）→ [personal-harness-kit](https://github.com/eremes81/personal-harness-kit/blob/main/README.zh-Hans.md)

<!-- translator-note -->
> **译注** — 本指南由韩文 [README.md](README.md) 在 AI 辅助下翻译而成。韩文原文保留在本仓库中，代码、路径与数字均未改动。
> 本工具包是韩文图书 [『직장인을 위한 AI 업무 설계의 기술』](https://www.yes24.com/product/goods/196815993)（Hanbit Media，韩文）的配套代码，因此工具包内部的内容全部保持韩文，包括 `2장/` … `13장/` 这样的文件夹名（每章一个存放可运行代码的文件夹；장 = “章”）、示例记忆、`CLAUDE.md`、代码注释以及脚本输出的信息。
>
> - **示例提示词保持韩文。** 只有当提示词中出现某条记忆 `keywords:` 行里的词时，这条记忆才会被调出；而示例记忆只有韩文关键词，所以请照原样输入韩文句子。若想用中文提问，请在列表中加入中文词，例如 `keywords: [회고, 주간, 돌아보기, 한 주, 정리, 复盘]`，然后说“重新生成 manifest”。匹配方式是普通的文本搜索，因此任何语言都适用。
> - **回答语言。** `CLAUDE.md` 的基本规则中写有 `언어: 한국어 기본`（“语言：默认韩语”）。请把这一行改成你使用的语言，然后说“重新生成 manifest”，`AGENTS.md` 和 `GEMINI.md` 也会随之更新。
> - 若本页与韩文原文不一致，以韩文原文为准。
<!-- /translator-note -->

> 本书附录。一个**下载后用 AI 编程代理打开整个文件夹即可运行**的最小驱动框架（harness）。
> 说明以 Claude Code 为准，但**同一个文件夹在 OpenAI Codex · Gemini CLI · Grok Build 中也能原样运行**（§6）。
> 它是把“随用随问”的聊天机器人，变成**记得你的规则并自动应用的同事**的
> 最小骨架。

用一句话概括本工具包的作用：**每次你向 AI 发话时，它都会自动找出与当前对话相关的你的规则、决定和反馈，
并先告诉 AI。**

---

## 0. 需要准备的东西

| 准备项 | 原因 | 确认方法 |
|--------|------|-----------|
| **AI 编程代理** — Claude Code（默认），或 OpenAI Codex · Gemini CLI · Grok Build | 用来打开这个文件夹的工具 | 启动应用 → 打开这个文件夹（Claude Code 以外的工具见 §6） |
| **Python 3**（3.8 及以上） | 钩子（hook）和脚本都用 Python 编写 | 问 AI：“装了 Python 吗？” |

> 如果没有 Python，对 Claude Code 说“帮我安装 Python”，它就会一步步引导你。
> （在 Windows 上从 [python.org] 安装时，关键是勾选 “Add to PATH”。）

---

## 1. 安装（3 步，5 分钟）

1. 把**整个文件夹**放到你想放的位置。（例如 `문서\내-하네스\`，即“文档\我的驱动框架”）
2. 打开 **Claude Code 桌面应用** → **把这个文件夹选为工作文件夹**。
3. 在第一次对话中这样说：
   > “读一下这个文件夹里的 CLAUDE.md，检查驱动框架是否正常运行。”

就这么简单。这个文件夹里有 `.claude/settings.json`，
所以**打开文件夹的那一刻，记忆自动注入钩子就会启用。**

---

## 2. 确认运行（30 秒）

这样问 Claude：

> “이번 주 회고 좀 도와줄래?”（“能帮我做一下本周复盘吗？”）

如果 `memory/decisions/주간회고-금요일오후.md` 这条规则被自动带入，
并且 Claude **事先知道**“我们约定每周五下午记录在 `retro/weekly/` 里”再作答，就说明成功了。

> 如果不行：对 Claude 说“重新生成 manifest”，然后再试一次。
> （内部会执行 `python scripts/build_manifest.py`。）
>
> 想更仔细地检查，就说 **“运行工具包自检”** → `python scripts/kit_selfcheck.py`。
> 它会一次检查语法、设置、钩子的实际运行（4 种代理的约定）、公开闸门、文档目录等 10 项，并用 ✅/❌ 显示结果。

---

## 3. 变成你自己的

### (1) 填写 CLAUDE.md
把 `CLAUDE.md` 中 `[[대괄호]]`（双方括号）的部分（姓名、职责、工作内容）换成你自己的。
也可以直接对 Claude 说“按我的情况填写 CLAUDE.md”。

### (2) 把自己的规则加为记忆
每当出现反复用到的个人规则，就对 Claude 说：
> “新建一条规则记忆——邮件要在 24 小时内回复，这条规则。”

这样 `memory/rules/` 中就会生成新文件，manifest 也会更新，
之后在相关对话中它就会自动浮现。

### (3) 删除示例记忆
熟悉之后，删除或修改 `memory/` 中的 3 个示例（报告、复盘、说明）。
删除后，只要说一句“重新生成 manifest”即可。

---

## 4. 文件夹说明

```
harness-starter-kit/
├─ README.md               ← （本文件的韩文原文）
├─ CLAUDE.md               ← 会话开始时 AI 自动读取的指南（原件）
├─ AGENTS.md · GEMINI.md   ← CLAUDE.md 的自动副本（供 Codex·Grok / Gemini 读取，请勿直接修改）
├─ .claude/
│  ├─ settings.json        ← 打开文件夹即启用钩子的设置（Claude Code · Grok Build）
│  └─ hooks/
│     ├─ inject_memory.py  ← 自动注入相关记忆的钩子（核心引擎，四种代理通用）
│     └─ retro_check.py    ← 会话开始时，若复盘积压则提醒（循环工程）
├─ .codex/hooks.json       ← 把同一个钩子接到 OpenAI Codex
├─ .gemini/settings.json   ← 把同一个钩子接到 Gemini CLI
├─ memory/                 ← 我的规则、决定、反馈、概念
│  ├─ rules/ decisions/ feedback/ concepts/
│  └─ _jit_manifest.json   ← 钩子读取的索引（自动生成）
├─ team_memory/            ← （可选）团队使用时：共享规则 + 每位成员的空间
│  ├─ shared/              ← 团队共同规则（仅在达成一致后修改）
│  ├─ atoms/               ← 团队共享记忆（与个人记忆一起自动注入）
│  └─ <이름>/              ← 每位成员（이름 = 姓名）的协作风格、笔记、复盘
├─ governance/             ← （可选）稳定与扩展阶段：成本防护 + 决策追踪
│  ├─ cost/prices.json     ← 单价表（直接根据官方价目表填写）
│  └─ decisions/           ← 决策卡（owner·rationale·反向追踪）
├─ scripts/
│  ├─ build_manifest.py    ← 扫描记忆并重新生成索引（个人 + 团队）
│  ├─ new_memory.py        ← 新建一条记忆
│  ├─ price_check.py       ← 计算调用成本（成本防护）
│  ├─ decision_track.py    ← 记录决策卡、反向追踪影响
│  ├─ sync_agent_docs.py   ← 同步 CLAUDE.md → AGENTS.md·GEMINI.md 副本（自动调用）
│  └─ kit_selfcheck.py     ← 完整性与可移植性自检 10 项（拿到手是否能原样运行？）
└─ retro/                  ← 每日、每周复盘（循环的燃料）
```

> **一个人使用**时可以忽略 `team_memory/`。**多人使用**时再启用这一层。
> 详细说明见 `team_memory/README.md`。

---

## 5. 为什么这样设计（原理）

- **CLAUDE.md** = 只放始终需要的最少上下文（我是谁）。自动加载。
- **记忆 + 钩子** = 其余内容“只在相关时”才取出。不浪费 token，要点也不会被淹没。
- **复盘循环** = 把反复出现的教训升级为规则 → 之后自动应用 → 驱动框架会自己成长。

这三者咬合在一起，聊天机器人就会从**每次都像初次见面的工具**，
变成**记得昨天的你的同事**。

---

## 6. 在其他 AI 代理中使用（Codex · Gemini CLI · Grok Build）

钩子引擎（`.claude/hooks/*.py`）只有**一套**。四种工具都遵循“把提示词以 JSON 形式传给 stdin，
把 stdout 中的 `hookSpecificOutput.additionalContext` 附加为上下文”这一**相同约定**，
因此各工具之间不同的**只有连接设置文件和指令文件的名称**。直接打开文件夹即可。

| 工具 | 读取的指令文件 | 钩子连接设置 | 首次需要做的事 |
|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | `.claude/settings.json` | 打开文件夹 → 完成 |
| **OpenAI Codex**（CLI·应用） | `AGENTS.md` | `.codex/hooks.json` | 在工具包根目录运行 `codex` → 对“是否信任此项目的钩子？”选择批准 |
| **Gemini CLI** | `GEMINI.md` | `.gemini/settings.json`（只有事件名是 `BeforeAgent`） | 在工具包根目录运行 `gemini` |
| **Grok Build**（xAI） | `AGENTS.md` | **直接读取 `.claude/settings.json`**（官方兼容） | 运行 `grok` → 用 `/hooks-trust` 批准项目钩子 |
| Cursor 等读取 `AGENTS.md` 的工具 | `AGENTS.md` | （钩子需按工具单独设置） | 只有指令自动生效，记忆注入需手动 |

- `AGENTS.md` · `GEMINI.md` 是 `CLAUDE.md` 的**自动副本**。修改时只改 `CLAUDE.md`，
  再执行“重新生成 manifest”（= `python scripts/build_manifest.py`），副本就会同步。
- 钩子命令先尝试 `python`，找不到时再用 `python3` 重试（为 macOS/Linux 准备）。
- Codex 以打开会话的文件夹为基准执行钩子命令，所以请**在工具包根目录**打开。
- 无论哪种工具，确认方法都一样：“이번 주 회고 좀 도와줄래?” → 若周五下午的规则先浮现，就说明成功。
- 实测验证（2026-09-05）：`kit_selfcheck.py` 按四种工具官方文档中的约定制作 4 种输入，放进实际的钩子中确认。
  Claude Code 是作者实际使用的环境，其余三种是按约定进行的验证。若工具一方的约定发生变化，请修改此表。

---

## 7. 许可证 · 公开前的注意事项

- 本工具包的代码和文档采用 **MIT 许可证**（见 `LICENSE` 文件）。可以自由使用、修改和分享。
- 示例内容可以自由改写使用。
- **公开（git push）前的检查**：务必确认 `memory/` 和 `retro/` 中没有混入个人信息或公司机密。
  这个工具包处理的是“我的记忆”，所以在记忆里写下什么，就决定了公开的范围。

---

## 8. 扩展（Obsidian · Notion 等）

记忆本来就是 **Markdown + 标签（frontmatter）+ `[[링크]]`（链接）** 的形式，因此和笔记应用很契合。
不过，不同工具的连接方式各不相同。

### Obsidian — 把文件夹作为仓库打开即可

在 Obsidian 中对 `memory/` 文件夹使用 **“打开文件夹作为仓库”**（Open folder as vault），就能原样打开。无需转换。
卡片之间的 `[[링크]]` 链接会直接显示在关系图谱中，你可以亲眼看到自己的知识是如何相互关联的。

> ⚠️ **仅靠 Obsidian 无法运行自动注入。** 运行钩子的是 AI 代理，而不是 Obsidian。
> 正确的组合是 **“用 Obsidian 查看 · 用代理运行”**，也就是从两边打开同一个文件夹。

> ⚠️ 用 Obsidian 的属性（Properties）编辑器修改标签时，`keywords: [a, b]` 可能会
> 被改写成多行列表。修改后请运行一次 **“重新生成 manifest”**。

### Notion 及其他网页工具 — 只做“拉取”，不要在钩子里调用

Notion 不在文件里，而在 API 的另一端。**不要在钩子里调用 API。**
钩子在你每次发话时都会运行，一旦中间隔着网络就会变慢；服务一停，**所有输入都会跟着停下。**

推荐的形式是**单向拉取**。

```
Notion 等外部工具  ──(偶尔运行的脚本)──▶  memory/*.md  ──(钩子保持原样)──▶  AI
```

这样钩子一行都不用改，外部工具只是**存放原件的地方**，不会成为运行时的依赖。
API 密钥不要写在代码里，请放在环境变量中（确认 `.gitignore` — §7）。

### 不推荐的做法

- **双向同步** — 双方会为哪边是最新的而冲突，一旦出错，记忆就会被删除。
- **在钩子内进行网络调用** — 理由同上。
- **下载自动安装脚本后直接运行** — 这与本工具包所教的“公开前检查”相违背。
  收到的文件应当是能打开阅读的形式。
