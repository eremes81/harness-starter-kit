# 하네스 스타터 키트 (Harness Starter Kit)

**🌐 언어:** **한국어 — 원본** · [English](README.en.md) · [日本語](README.ja.md) · [ไทย](README.th.md) · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

📖 이 구조(메모리·훅·회고)를 처음부터 만들어 가는 무료 책 → [게임 기획 실무에서 바로 쓰는 AI·클로드 코드 활용법](https://github.com/eremes81/game-design-ai-practice)

🧭 저자가 실제로 쓰는 하네스 전체판(Claude Code · Codex · Gemini CLI · Grok Build) → [personal-harness-kit](https://github.com/eremes81/personal-harness-kit) · [5분 시작: 첫 규칙 확인](https://github.com/eremes81/personal-harness-kit#-5%EB%B6%84-%EC%8B%9C%EC%9E%91-%ED%8F%B4%EB%8D%94%EC%97%90%EC%84%9C-%EC%B2%AB-%EA%B7%9C%EC%B9%99-%ED%99%95%EC%9D%B8)

> 책 부록. **받아서 폴더째 AI 코딩 에이전트로 열면 바로 도는** 최소 하네스입니다.
> Claude Code 기준으로 설명하지만, **OpenAI Codex · Gemini CLI · Grok Build 에서도 같은 폴더가 그대로 돕니다**(§6).
> 챗봇을 "그때그때 쓰는" 단계에서, **내 규칙을 기억하고 자동으로 적용하는 동료**로
> 바꾸는 가장 작은 뼈대입니다.

이 키트가 하는 일 한 줄: **내가 말을 걸 때마다, 지금 대화에 관련된 내 규칙·결정·피드백을
자동으로 찾아 AI 에게 먼저 알려 줍니다.**

---

## 0. 필요한 것 (준비물)

| 준비물 | 이유 | 확인 방법 |
|--------|------|-----------|
| **AI 코딩 에이전트** — Claude Code(기본), 또는 OpenAI Codex · Gemini CLI · Grok Build | 이 폴더를 여는 도구 | 앱 실행 → 이 폴더 열기 (Claude Code 외 도구는 §6) |
| **Python 3** (3.8 이상) | 훅과 스크립트가 파이썬 | AI 에게 "파이썬 설치돼 있어?"라고 물어보세요 |

> Python 이 없다면, Claude Code 에게 "파이썬 설치를 도와줘"라고 하면 안내해 줍니다.
> (Windows 는 [python.org] 설치 시 "Add to PATH" 체크가 핵심입니다.)

---

## 1. 설치 (3단계, 5분)

1. **이 폴더를 통째로** 원하는 위치에 둡니다. (예: `문서\내-하네스\`)
2. **Claude Code 데스크톱 앱**을 열고 → **이 폴더를 작업 폴더로 선택**합니다.
3. 첫 대화에서 이렇게 말합니다:
   > "이 폴더의 CLAUDE.md 를 읽고, 하네스가 동작하는지 점검해줘."

끝입니다. 이 폴더에는 `.claude/settings.json` 이 들어 있어서,
폴더를 여는 순간 **메모리 자동 주입 훅이 켜집니다.**

---

## 2. 동작 확인 (30초)

Claude 에게 이렇게 물어보세요:

> "이번 주 회고 좀 도와줄래?"

`memory/decisions/주간회고-금요일오후.md` 규칙이 자동으로 딸려 들어와,
Claude 가 "금요일 오후에 `retro/weekly/` 에 남기기로 했었죠"를 **먼저 알고** 답하면 성공입니다.

> 안 되면: Claude 에게 "매니페스트 다시 만들어줘"라고 한 뒤 다시 시도하세요.
> (내부적으로 `python scripts/build_manifest.py` 를 실행합니다.)
>
> 더 꼼꼼히 보려면 **"키트 자체검사 돌려줘"** → `python scripts/kit_selfcheck.py`.
> 문법·설정·훅 실동작(4개 에이전트 규약)·공개 게이트·문서 목차까지 10가지를 한 번에 검사하고 ✅/❌ 로 보여 줍니다.

---

## 3. 내 것으로 만들기

### (1) CLAUDE.md 채우기
`CLAUDE.md` 의 `[[대괄호]]` 부분(이름·역할·하는 일)을 당신 것으로 바꾸세요.
Claude 에게 "CLAUDE.md 를 내 상황에 맞게 채워줘"라고 해도 됩니다.

### (2) 내 규칙을 메모리로 추가하기
반복되는 나만의 규칙이 생길 때마다 Claude 에게:
> "새 규칙 메모리 만들어줘 — 이메일 회신은 24시간 안에, 라는 규칙"

그러면 `memory/rules/` 에 새 파일이 생기고, 매니페스트가 갱신되어
다음부터 관련 대화에서 자동으로 떠오릅니다.

### (3) 예시 메모리 지우기
익숙해지면 `memory/` 의 예시 3개(보고서·회고·설명)를 지우거나 고치세요.
지운 뒤에는 "매니페스트 다시 만들어줘"만 해주면 됩니다.

---

## 4. 폴더 안내

```
harness-starter-kit/
├─ README.md               ← (이 파일)
├─ CLAUDE.md               ← 세션 시작 시 AI 가 자동으로 읽는 가이드 (원본)
├─ AGENTS.md · GEMINI.md   ← CLAUDE.md 의 자동 사본 (Codex·Grok / Gemini 가 읽음, 직접 수정 X)
├─ .claude/
│  ├─ settings.json        ← 폴더를 열면 훅을 켜는 설정 (Claude Code · Grok Build)
│  └─ hooks/
│     ├─ inject_memory.py  ← 관련 메모리를 자동 주입하는 훅 (핵심 엔진, 네 에이전트 공용)
│     └─ retro_check.py    ← 세션 시작 시 회고가 밀렸으면 알림 (루프 엔지니어링)
├─ .codex/hooks.json       ← 같은 훅을 OpenAI Codex 에 연결
├─ .gemini/settings.json   ← 같은 훅을 Gemini CLI 에 연결
├─ memory/                 ← 내 규칙·결정·피드백·개념
│  ├─ rules/ decisions/ feedback/ concepts/
│  └─ _jit_manifest.json   ← 훅이 읽는 색인 (자동 생성물)
├─ team_memory/            ← (선택) 팀으로 쓸 때: 공유 규칙 + 팀원별 공간
│  ├─ shared/              ← 팀 공통 규칙 (합의 후에만 수정)
│  ├─ atoms/               ← 팀 공유 메모리 (개인과 함께 자동 주입)
│  └─ <이름>/              ← 팀원별 협업 스타일·메모·회고
├─ governance/             ← (선택) 정착·확장 시: 비용 가드 + 의사결정 추적
│  ├─ cost/prices.json     ← 단가 표 (공식표에서 직접 채움)
│  └─ decisions/           ← 결정 카드 (owner·rationale·역추적)
├─ scripts/
│  ├─ build_manifest.py    ← 메모리를 스캔해 색인 재생성 (개인+팀)
│  ├─ new_memory.py        ← 새 메모리 한 장 생성
│  ├─ price_check.py       ← 호출 비용 계산 (비용 가드)
│  ├─ decision_track.py    ← 결정 카드 박제·영향 역추적
│  ├─ sync_agent_docs.py   ← CLAUDE.md → AGENTS.md·GEMINI.md 사본 동기화 (자동 호출)
│  └─ kit_selfcheck.py     ← 무결성·이식성 자체검사 10종 (받은 그대로 도는가?)
└─ retro/                  ← 일간·주간 회고 (루프의 연료)
```

> **혼자면** `team_memory/` 는 무시해도 됩니다. **여럿이 쓰면** 이 층을 켜세요.
> 자세한 설명은 `team_memory/README.md`.

---

## 5. 왜 이렇게 만들었나 (원리)

- **CLAUDE.md** = 항상 필요한 최소한의 맥락(내가 누구인지)만. 자동 로드.
- **메모리 + 훅** = 나머지는 "관련될 때만" 꺼낸다. 토큰 낭비 없이, 핵심이 안 묻힌다.
- **회고 루프** = 반복되는 교훈을 규칙으로 승격 → 다음부터 자동 적용 → 하네스가 스스로 자란다.

이 세 가지가 맞물리면, 챗봇은 **매번 처음 만나는 도구**에서
**어제의 나를 기억하는 동료**로 바뀝니다.

---

## 6. 다른 AI 에이전트에서 쓰기 (Codex · Gemini CLI · Grok Build)

훅 엔진(`.claude/hooks/*.py`)은 **한 벌**입니다. 네 도구가 모두 "프롬프트를 JSON 으로 stdin 에 주고,
stdout 의 `hookSpecificOutput.additionalContext` 를 컨텍스트로 붙인다"는 **같은 규약**을 쓰기 때문에,
도구별로는 **연결 설정 파일과 지침 파일 이름만** 다릅니다. 폴더를 그대로 열면 됩니다.

| 도구 | 읽는 지침 파일 | 훅 연결 설정 | 처음 한 번 할 일 |
|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | `.claude/settings.json` | 폴더 열기 → 끝 |
| **OpenAI Codex** (CLI·앱) | `AGENTS.md` | `.codex/hooks.json` | 키트 루트에서 `codex` 실행 → "이 프로젝트의 훅을 신뢰할까요?" 에 승인 |
| **Gemini CLI** | `GEMINI.md` | `.gemini/settings.json` (이벤트 이름만 `BeforeAgent`) | 키트 루트에서 `gemini` 실행 |
| **Grok Build** (xAI) | `AGENTS.md` | **`.claude/settings.json` 을 그대로 읽음**(공식 호환) | `grok` 실행 → `/hooks-trust` 로 프로젝트 훅 승인 |
| Cursor 등 `AGENTS.md` 를 읽는 도구 | `AGENTS.md` | (훅은 도구별 설정 필요) | 지침만 자동 적용, 메모리 주입은 수동 |

- `AGENTS.md` · `GEMINI.md` 는 `CLAUDE.md` 의 **자동 사본**입니다. 고칠 때는 `CLAUDE.md` 만 고치고
  "매니페스트 다시 만들어줘"(= `python scripts/build_manifest.py`)를 실행하면 사본이 따라옵니다.
- 훅 명령은 `python` 을 먼저 시도하고 없으면 `python3` 로 다시 시도합니다(macOS/Linux 대비).
- Codex 는 세션을 연 폴더 기준으로 훅 명령을 실행하므로, **키트 루트에서** 여세요.
- 동작 확인은 어느 도구든 같습니다: "이번 주 회고 좀 도와줄래?" → 금요일 오후 규칙이 먼저 떠오르면 성공.
- 검증 실측(2026-09-05): 네 도구의 공식 문서 규약대로 만든 입력 4종을 `kit_selfcheck.py` 가 실제 훅에 넣어 확인합니다.
  Claude Code 는 저자 실운영 환경, 나머지 셋은 규약 기준 검증입니다 — 도구 쪽 규약이 바뀌면 이 표를 고쳐 주세요.

---

## 7. 라이선스 · 공개 전 주의사항

- 이 키트의 코드·문서는 **MIT 라이선스**입니다(`LICENSE` 파일 참조). 자유롭게 쓰고 고치고 나눠 쓰세요.
- 예시 내용은 자유롭게 고쳐 쓰세요.
- **공개(git push) 전 점검**: `memory/` 와 `retro/` 에 개인정보·회사 기밀이 들어가지 않았는지
  반드시 확인하세요. 이 키트는 "내 기억"을 다루므로, 기억에 무엇을 적는지가 곧 공개 범위입니다.

---

## 8. 확장하기 (옵시디언 · 노션 등)

메모리가 이미 **마크다운 + 꼬리표(frontmatter) + `[[링크]]`** 형식이라, 노트 앱과 잘 붙습니다.
다만 도구마다 붙는 방식이 다릅니다.

### 옵시디언 — 폴더를 볼트로 열면 끝

`memory/` 폴더를 옵시디언에서 **"폴더를 볼트로 열기"** 하면 그대로 열립니다. 변환이 필요 없습니다.
카드끼리의 `[[링크]]`가 그래프 뷰에 그대로 그려지므로, 내 지식이 어떻게 얽혀 있는지 눈으로 봅니다.

> ⚠️ **옵시디언만으로는 자동 주입이 돌지 않습니다.** 훅을 실행하는 건 AI 에이전트이지 옵시디언이 아닙니다.
> 제대로 된 조합은 **"옵시디언으로 보고 · 에이전트로 돌린다"** — 같은 폴더를 양쪽에서 여는 것입니다.

> ⚠️ 옵시디언의 속성(Properties) 편집기로 꼬리표를 고치면 `keywords: [a, b]` 가
> 여러 줄 목록으로 다시 써질 수 있습니다. 고친 뒤에는 **"매니페스트 다시 만들어줘"** 를 한 번 실행하세요.

### 노션 · 기타 웹 도구 — "받아오기"만, 훅 안에서 부르지 않기

노션은 파일이 아니라 API 너머에 있습니다. **훅 안에서 API 를 부르면 안 됩니다.**
훅은 말을 걸 때마다 매번 돌기 때문에, 네트워크가 끼면 느려지고 서비스가 멈추면 **모든 입력이 함께 멈춥니다.**

권하는 모양은 **단방향 받아오기** 입니다.

```
노션 등 외부 도구  ──(가끔 실행하는 스크립트)──▶  memory/*.md  ──(지금 훅 그대로)──▶  AI
```

이렇게 하면 훅은 한 줄도 고치지 않고, 외부 도구는 **원본을 두는 곳**일 뿐 실행 중 의존이 되지 않습니다.
API 키는 코드에 적지 말고 환경변수로 두세요(`.gitignore` 확인 — §7).

### 권하지 않는 것

- **양방향 동기화** — 어느 쪽이 최신인지 다투게 되고, 잘못 돌면 메모리가 지워집니다.
- **훅 안에서의 네트워크 호출** — 위와 같은 이유.
- **자동 설치 스크립트를 받아서 바로 실행하기** — 이 키트가 가르치는 "공개 전 점검"과 어긋납니다.
  받은 파일은 열어서 읽을 수 있는 형태여야 합니다.
