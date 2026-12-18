# Harness Starter Kit

**🌐 Languages:** [한국어 — Original](README.md) · **English** · [日本語](README.ja.md) · [ไทย](README.th.md) · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

📖 Free book that builds this structure (memory, hooks, retrospectives) from scratch → [AI Workflow for Game Designers](https://github.com/eremes81/game-design-ai-practice-en)

🧭 The full harness the author actually uses (Claude Code · Codex · Gemini CLI · Grok Build) → [personal-harness-kit](https://github.com/eremes81/personal-harness-kit/blob/main/README.en.md) · [5-minute quickstart](https://github.com/eremes81/personal-harness-kit/blob/main/README.en.md#-5-minute-quickstart-verify-your-first-rule)

<!-- translator-note -->
> **Translator's note** — This guide was translated from the Korean [README.md](README.md) with AI assistance. The Korean original stays in this repository, and code, paths and numbers are unchanged.
> The kit accompanies the Korean book [『직장인을 위한 AI 업무 설계의 기술』](https://www.yes24.com/product/goods/196815993) (Hanbit Media, Korean), so everything inside it stays in Korean: folder names such as `2장/` … `13장/` (one folder of runnable code per book chapter; 장 = "chapter"), the example memories, `CLAUDE.md`, code comments and script messages.
>
> - **Example prompts stay in Korean.** A memory comes up only when a word from its `keywords:` line appears in your prompt, and the example memories have Korean keywords only. Type the Korean sentences as written. To ask in English, add English words to the list, for example `keywords: [회고, 주간, 돌아보기, 한 주, 정리, retro]`, then say "Rebuild the manifest". Matching is a plain text search, so any language works.
> - **Answer language.** The basic rules in `CLAUDE.md` include `언어: 한국어 기본` ("Language: Korean by default"). Change that line to your language, then say "Rebuild the manifest" so that `AGENTS.md` and `GEMINI.md` follow.
> - If this page and the Korean original disagree, follow the Korean original.
<!-- /translator-note -->

> The book's appendix. A minimal harness that **runs as soon as you open the whole folder in an AI coding agent**.
> The explanation is based on Claude Code, but **the same folder runs as-is in OpenAI Codex · Gemini CLI · Grok Build too** (§6).
> It is the smallest skeleton that turns a chatbot you use "now and then"
> into **a colleague that remembers your rules and applies them automatically**.

What this kit does, in one line: **every time you talk to the AI, it automatically finds your rules, decisions and feedback
related to the current conversation and tells the AI about them first.**

---

## 0. What you need

| Requirement | Why | How to check |
|--------|------|-----------|
| **An AI coding agent** — Claude Code (default), or OpenAI Codex · Gemini CLI · Grok Build | The tool that opens this folder | Launch the app → open this folder (for tools other than Claude Code, see §6) |
| **Python 3** (3.8 or later) | The hooks and scripts are written in Python | Ask the AI: "Is Python installed?" |

> If you don't have Python, ask Claude Code "Help me install Python" and it will walk you through it.
> (On Windows, the key step when installing from [python.org] is ticking "Add to PATH".)

---

## 1. Installation (3 steps, 5 minutes)

1. Put **the whole folder** wherever you like. (e.g. `문서\내-하네스\`, i.e. Documents\my-harness)
2. Open the **Claude Code desktop app** → **select this folder as the working folder**.
3. In the first conversation, say:
   > "Read CLAUDE.md in this folder and check whether the harness is working."

That's all. This folder contains `.claude/settings.json`, so
**the automatic memory-injection hook turns on the moment you open the folder.**

---

## 2. Check that it works (30 seconds)

Ask Claude this:

> "이번 주 회고 좀 도와줄래?" ("Can you help me with this week's retrospective?")

It works if the rule in `memory/decisions/주간회고-금요일오후.md` comes along automatically
and Claude answers **already knowing** "we agreed to record it in `retro/weekly/` on Friday afternoons".

> If it doesn't: tell Claude "Rebuild the manifest", then try again.
> (Internally this runs `python scripts/build_manifest.py`.)
>
> For a more thorough look, say **"Run the kit self-check"** → `python scripts/kit_selfcheck.py`.
> It checks 10 things in one go — syntax, settings, actual hook behaviour (the conventions of 4 agents), the publishing gate and the document outline — and shows the results as ✅/❌.

---

## 3. Making it yours

### (1) Fill in CLAUDE.md
Replace the `[[대괄호]]` (double-bracket) parts of `CLAUDE.md` (name, role, what you do) with your own.
You can also tell Claude "Fill in CLAUDE.md to fit my situation."

### (2) Add your own rules as memories
Whenever a rule of your own keeps coming back, tell Claude:
> "Make a new rule memory — the rule that email replies go out within 24 hours."

A new file then appears in `memory/rules/`, the manifest is updated,
and from then on the rule comes up automatically in related conversations.

### (3) Delete the example memories
Once you're used to it, delete or edit the 3 examples in `memory/` (report, retrospective, explanation).
After deleting them, just say "Rebuild the manifest".

---

## 4. Folder guide

```
harness-starter-kit/
├─ README.md               ← (this file, Korean original)
├─ CLAUDE.md               ← Guide the AI reads automatically at session start (the original)
├─ AGENTS.md · GEMINI.md   ← Automatic copies of CLAUDE.md (read by Codex·Grok / Gemini; do not edit directly)
├─ .claude/
│  ├─ settings.json        ← Settings that turn on the hooks when you open the folder (Claude Code · Grok Build)
│  └─ hooks/
│     ├─ inject_memory.py  ← Hook that injects related memories automatically (core engine, shared by all four agents)
│     └─ retro_check.py    ← Alerts you at session start if retrospectives have piled up (loop engineering)
├─ .codex/hooks.json       ← Connects the same hook to OpenAI Codex
├─ .gemini/settings.json   ← Connects the same hook to Gemini CLI
├─ memory/                 ← My rules, decisions, feedback and concepts
│  ├─ rules/ decisions/ feedback/ concepts/
│  └─ _jit_manifest.json   ← Index the hook reads (generated automatically)
├─ team_memory/            ← (optional) For team use: shared rules + a space for each member
│  ├─ shared/              ← Team-wide rules (edit only after agreement)
│  ├─ atoms/               ← Team shared memory (injected automatically together with personal memory)
│  └─ <이름>/              ← Per member (이름 = name): collaboration style, notes, retrospectives
├─ governance/             ← (optional) When settling in and scaling: cost guard + decision tracking
│  ├─ cost/prices.json     ← Price table (fill in yourself from the official price list)
│  └─ decisions/           ← Decision cards (owner · rationale · back-tracing)
├─ scripts/
│  ├─ build_manifest.py    ← Scans memories and regenerates the index (personal + team)
│  ├─ new_memory.py        ← Creates one new memory
│  ├─ price_check.py       ← Calculates call costs (cost guard)
│  ├─ decision_track.py    ← Records decision cards and traces their impact back
│  ├─ sync_agent_docs.py   ← Syncs CLAUDE.md → AGENTS.md·GEMINI.md copies (called automatically)
│  └─ kit_selfcheck.py     ← 10 integrity and portability self-checks (does it run exactly as received?)
└─ retro/                  ← Daily and weekly retrospectives (fuel for the loop)
```

> **If you work alone**, you can ignore `team_memory/`. **If several people use it**, turn this layer on.
> For details, see `team_memory/README.md`.

---

## 5. Why it is built this way (principles)

- **CLAUDE.md** = only the minimum context that is always needed (who I am). Loaded automatically.
- **Memory + hook** = everything else comes out "only when relevant". No wasted tokens, and the essentials don't get buried.
- **Retrospective loop** = recurring lessons are promoted to rules → applied automatically from then on → the harness grows on its own.

When these three mesh, the chatbot changes from **a tool you meet for the first time, every time**
into **a colleague who remembers yesterday's you**.

---

## 6. Using other AI agents (Codex · Gemini CLI · Grok Build)

There is **one set** of hook engines (`.claude/hooks/*.py`). All four tools use **the same convention** — "pass the prompt as JSON on stdin,
and attach `hookSpecificOutput.additionalContext` from stdout as context" — so between tools
**only the connection settings file and the instruction file name** differ. Just open the folder as it is.

| Tool | Instruction file it reads | Hook connection settings | What to do once, the first time |
|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | `.claude/settings.json` | Open the folder → done |
| **OpenAI Codex** (CLI·app) | `AGENTS.md` | `.codex/hooks.json` | Run `codex` in the kit root → approve the prompt "Trust this project's hooks?" |
| **Gemini CLI** | `GEMINI.md` | `.gemini/settings.json` (only the event name differs: `BeforeAgent`) | Run `gemini` in the kit root |
| **Grok Build** (xAI) | `AGENTS.md` | **Reads `.claude/settings.json` as-is** (officially compatible) | Run `grok` → approve the project hooks with `/hooks-trust` |
| Cursor and other tools that read `AGENTS.md` | `AGENTS.md` | (hooks need tool-specific settings) | Instructions apply automatically; memory injection is manual |

- `AGENTS.md` · `GEMINI.md` are **automatic copies** of `CLAUDE.md`. When you edit, change only `CLAUDE.md` and
  run "Rebuild the manifest" (= `python scripts/build_manifest.py`); the copies follow.
- The hook command tries `python` first and, if it isn't there, tries again with `python3` (for macOS/Linux).
- Codex runs hook commands relative to the folder where the session was opened, so open it **from the kit root**.
- The check is the same in every tool: "이번 주 회고 좀 도와줄래?" → it works if the Friday-afternoon rule comes up first.
- Verification (2026-09-05): `kit_selfcheck.py` feeds 4 inputs, built to each tool's officially documented convention, into the actual hook.
  Claude Code is the author's real working environment; the other three are verified against their conventions. If a tool changes its convention, please update this table.

---

## 7. License · before you publish

- The code and documents in this kit are under the **MIT License** (see the `LICENSE` file). Use, change and share them freely.
- Feel free to rewrite the example content.
- **Check before publishing (git push)**: always make sure no personal information or company secrets have found their way into `memory/` and `retro/`.
  This kit deals with "my memory", so what you write into that memory is exactly what you make public.

---

## 8. Extending it (Obsidian · Notion, etc.)

The memories are already in **Markdown + tags (frontmatter) + `[[링크]]` (links)** form, so they work well with note apps.
How they connect, however, differs by tool.

### Obsidian — open the folder as a vault, and you're done

Open the `memory/` folder in Obsidian with **"Open folder as vault"** and it opens as it is. No conversion needed.
The `[[링크]]` links between cards are drawn directly in the graph view, so you can see how your knowledge is connected.

> ⚠️ **Obsidian alone does not run automatic injection.** The hook is run by the AI agent, not by Obsidian.
> The right combination is **"view it in Obsidian · run it with the agent"** — opening the same folder from both sides.

> ⚠️ If you edit tags with Obsidian's Properties editor, `keywords: [a, b]` may be
> rewritten as a multi-line list. After editing, run **"Rebuild the manifest"** once.

### Notion and other web tools — "pull in" only, never call them from inside the hook

Notion is behind an API, not in files. **Do not call the API from inside the hook.**
The hook runs every time you speak, so if a network is involved it slows down, and if the service stops, **every input stops with it.**

The shape we recommend is a **one-way pull**.

```
Notion or another external tool  ──(a script you run now and then)──▶  memory/*.md  ──(the hook, unchanged)──▶  AI
```

This way the hook doesn't change by a single line, and the external tool is only **the place where the originals live**, not something the running harness depends on.
Don't write API keys in code; keep them in environment variables (check `.gitignore` — §7).

### What we don't recommend

- **Two-way sync** — the two sides end up fighting over which one is newer, and if it misfires, memories get deleted.
- **Network calls inside the hook** — for the same reason as above.
- **Downloading an auto-install script and running it straight away** — this goes against the "check before publishing" this kit teaches.
  Files you receive should be in a form you can open and read.
