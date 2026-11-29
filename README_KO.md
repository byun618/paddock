# paddock

[English](README.md) | **한국어**

> **AI 작업 흐름을 프로젝트에 맞게 깔아 주는 Claude Code 플러그인.**
> 대상 레포에서 **「이 레포에 paddock 적용해줘」** 한 문장이면, 코드베이스를 읽고 프로젝트별 설계를 써서 승인받은 뒤
> 규칙·역할·스킬·승인 게이트·도구 매핑을 깐다. 새 버전이 나오면 프로젝트가 채운 내용을 지킨 채 갱신한다.

**상태:** 0.x 개발 중 — minor 버전이 깨는 변경을 포함할 수 있다([CHANGELOG](CHANGELOG.md)). 깔리는 자산과 작업 문서는 **한국어**다.

## 무엇을 해결하나

- **「다 됐습니다」인데 안 되어 있다** — 구현 전에 판정 기준을 박고, 구현자와 다른 세션이 리뷰하고, 증거가 있는 것만 통과로 적는다
- **세션이 끝나면 맥락이 사라진다** — 분석·기준·리뷰·판정을 전부 파일로 남기고, 세션끼리도 파일로 주고받는다
- **AI 가 혼자 끝까지 달려간다** — 구현 시작 전, 채택 전, PR 생성 전 세 곳에서 반드시 멈추고 승인을 받는다
- **프로젝트마다 흐름을 처음부터 만든다** — 뼈대는 그대로 복사하고, 달라야 하는 곳만 LLM 이 코드베이스를 보고 쓴다
- **깔고 나면 원본과 갈라진다** — 버전 lock 과 `sync` 로 고정 부분만 갱신하고, 프로젝트가 고친 곳은 덮지 않고 멈춘다

## 시작하기

```sh
claude plugin marketplace add byun618/paddock
claude plugin install paddock@paddock
```

그다음 대상 레포에서:

```
이 레포에 paddock 적용해줘
```

필요한 것: Claude Code · git · [GitHub CLI](https://cli.github.com/) · Node.js · [gitleaks](https://github.com/gitleaks/gitleaks)(**없으면 pre-commit 훅이 모든 커밋을 막는다**). 리뷰를 다른 도구에 맡기려면 Codex·Grok CLI(선택).

## 이렇게 말하면 된다

| 하고 싶은 것 | 말 | 스킬 |
| --- | --- | --- |
| 레포에 깔기 | 「이 레포에 paddock 적용해줘」 · `/paddock:adopt` | adopt |
| 이미 깐 설계 바꾸기 | 「harness 를 orca 로 바꾸자」 | adopt (재적용) |
| 작업 하나 시작 | 「ABC-12 시작하자」 (트래커가 없으면 슬러그로) | task-start → task-coordinate |
| 머지 뒤 마무리 | 「ABC-12 마무리하자」 | task-close |
| 새 버전 반영 | 「paddock 업데이트」 · `/paddock:sync` | sync |

쓰지 않는 곳: CLAUDE.md·AGENTS.md 한 파일만 쓰거나 고치기, 에이전트 팀 짜기, 단발 코드 리뷰.

## 작업 하나가 흘러가는 모양

```
본체 세션     task-start     worktree·브랜치, 코디네이터 세션 기동
                │
코디네이터     분석 → 판정 기준 → 킥오프   ── ⛔ 게이트 ⓪ 구현 시작 승인
                │
워커 세션     구현 (별도 세션·별도 브랜치)
                │
리뷰어 세션    코드 리뷰 (구현자와 다른 세션, 재리뷰도 새 세션)
                │
코디네이터     판정 → 명세 함께 확인       ── ⛔ 게이트 ① 채택 승인
              사용자 확인                 ── ⛔ 게이트 ② PR 생성 승인
                │
본체 세션     task-close     머지(사용자 확인 뒤)·머지 뒤 확인·회고·정리
```

게이트 사이는 스스로 진행하고, 게이트에서는 반드시 멈춘다. 작업 문서는 별도 레포 `<프로젝트>-specs/<작업>/` 에 쌓인다.

## 무엇이 깔리나

```
your-project/
├── AGENTS.md · CLAUDE.md      # 지도 — 흐름·브랜치 규약·어디를 고치나
├── .agents/                   # 규칙·역할·task 스킬·harness 매핑의 원본
├── .claude/ · .codex/         # .agents/ 를 가리키는 링크 — Claude Code 와 Codex 가 같은 규칙을 읽는다
├── .githooks/ · scripts/      # 시크릿 점검 · PR·정리 스크립트
└── .paddock/                  # 버전·lock·설계 기록
```

전체 트리는 [docs/reference.md](docs/reference.md#적용-결과).

## 어떻게 동작하나

**고정 뼈대 + 설계 슬롯.** 게이트 흐름·판정표·리뷰어·스크립트는 paddock 이 결정적으로 렌더해 그대로 깐다.
프로젝트마다 달라야 하는 곳 — 테스트 명령, 사용자가 실제로 쓰는 실행 경로, 건드리면 안 되는 데이터, 리뷰 관점, 출고 방식 — 만
표시된 슬롯으로 남기고, adopt 가 대상에서 확인한 사실로 채운다. sync 는 고정 부분만 새 버전으로 덮고 슬롯 내용은 옮겨 담는다.

**큰 틀만 고정, 세부는 적용 때 대화로.** 출고처럼 프로젝트마다 크게 다른 것은 정해 두지 않는다. adopt 가 옵션을 제안하고 사용자가 고른다
(「정하지 않음」도 선택지).

**절차와 도구의 분리.** task 스킬에는 터미널 명령이 없다. 「세션 기동」「완료 감지」 같은 능력 이름만 쓰고 명령은 도구별 매핑에 둔다.
그냥 터미널(tmux·iTerm2)에서도 돌고, 도구가 못 하는 것은 판정표에 공백으로 적는다 — 약한 보장을 강한 보장처럼 적지 않는다.

자세히: [docs/reference.md](docs/reference.md) — 층·모듈, 설계 슬롯 표, sync 처리표, harness 보장 수준.

## 최근 바뀐 것

- **0.12** — 채택 전에 명세를 사용자와 함께 대조한다(`spec-check.md`). adopt·sync 결정을 선택창으로 묻는다
- **0.11** — 출고를 고정 층에서 빼고 적용 때 옵션 제안으로. 코디네이터가 만든 worktree 를 사이드바에서 묶고 리뷰 뒤 정리

## 이 레포

`skills/`(adopt·sync) · `bin/`(paddock-render·paddock-check) · `assets/`(대상에 까는 자산) · `templates/` · `evals/` · `scripts/`(검사·시험).
자산 규약의 원본은 [`assets/README.md`](assets/README.md).

## 라이선스

[MIT](LICENSE)
