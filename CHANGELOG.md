# Changelog

형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/), 버전은 [SemVer](https://semver.org/lang/ko/).
0.x 동안은 minor 가 깨는 변경을 포함할 수 있다.
`### 재감사` 절은 대상 레포에서 판단이 필요한 변경(새 슬롯·새 변수·바뀐 원칙·바뀐 seed·이름 바뀜)만 적는다 — sync 스킬이 이 절을 읽는다.

## [0.15.0] - 2026-12-18

### Added

- agent-tools: opencode 절 — `opencode models <provider>` 로 카탈로그 확인(있음/없음/확인 실패), 사용량은 「확인 실패」, headless 는 stdin 을 닫아야 멈추지 않는다는 것과 자동 거절되는 권한, 무료 모델 이름이 판마다 바뀐다는 것

### Changed

- task-start 3단계 기동 전 확인과 adopt 검증: 역할 표의 도구에 더해 외부 서치 도구(D13)도 agent-tools 절대로 확인한다

### 재감사

- D13 에 외부 서치 도구가 적혀 있으면 첫 task-start 부터 그 도구도 기동 전 확인 대상이 된다 — agent-tools 에 절이 없는 도구면 「확인 실패」로 적힌다
- 외부 서치에 opencode(DeepSeek 등 무료 모델)를 더할지 D13 에서 다시 본다. 무료 모델은 입력을 모델 개선에 쓰므로 보낼 질문의 범위(공개 사실만)를 함께 정한다

## [0.14.0] - 2026-12-16

### Added

- learnings 형식에 `Observed` 칸 — 배움을 겪은 날짜·역할·그 역할 모델의 전체 식별자. 모델 약점의 우회책을 모델이 바뀐 뒤 가려내기 위해서다
- learnings 「상한과 압축」: 모델 교체 재검토(항목 단위) — `Observed` 모델이 그 역할의 지금 모델과 다르거나 `Observed` 가 없는 항목은 지금 모델로도 필요한지 보고, 재현되지 않는 우회책은 지운다
- task-close §5: 회고 때 항목마다 `Observed` 모델을 `defaults.md` 와 대조한다. defaults.rules: 모델 식별자를 올리면 그 역할 항목이 다음 회고의 재검토 대상이 된다

### 재감사

- 기존 `.agents/learnings/<영역>.md` 항목에는 `Observed` 가 없다 — 다음 회고에서 모두 모델 교체 재검토 대상이 된다. 겪은 역할·모델을 일감 기록(00-start.md 역할 구성)에서 알 수 있으면 sync 때 채우는 안을 내고, 모르면 비워 두어 회고에서 확인하게 한다
- 프로젝트가 learnings 형식에 모델·날짜 칸을 먼저 넣었으면 sync 가 충돌로 멈춘다 — 이 버전 문장으로 받고, 기존 칸 값은 `Observed` 로 옮긴다

## [0.13.0] - 2026-12-15

### Changed

- 트래커 상태 이름을 고정 문구에서 뺐다 — task-coordinate·bundle·task-close 는 「분석·구현·검증·완료 단계 상태」로만 쓰고, 실제 상태 이름은 task-start D3 의 단계→상태 대응표에서 받는다
- task-start 5단계: 어느 단계든 전이 전에 현재 상태를 읽고, 대응이 「전이 없음」이거나 이미 그 상태·앞선 상태면 전이하지 않는다 — 뒤로 가는 전이를 막지 않는 트래커 대비
- adopt 설계 안내의 D3 항목: 단계→상태 대응표·상태 진행 순서·현재 상태 읽는 법을 쓴다
- 자산 규약의 예시 일감 접두를 `ABC` 로. 공개 검사가 여러 일감 접두를 단어 경계로 본다(이 레포 개발용, 대상에 깔리지 않음)

### 재감사

- task-start D3(5단계 쪽)에 단계→상태 대응표(시작·분석·구현·검증·완료 → 상태 이름 또는 「전이 없음」)가 있는지 본다. 없으면 지금까지 고정 문구가 가리키던 상태(분석 중·개발 중·검증 중·완료)를 이 트래커의 실제 상태로 옮겨 적는 안을 낸다 — 상태가 적은 트래커는 여러 단계를 한 상태로 모으고, 같은 상태로 가는 단계는 전이하지 않는다
- D3 에 현재 상태를 읽는 도구 호출과 상태 진행 순서가 있는지 본다 — 전이 전 확인에 쓴다. 전용 호출이 없는 트래커(라벨 기반 등)는 상세 조회를 적는다. 트래커가 뒤로 가는 전이를 막더라도 읽기 단계는 생략하지 않는다
- 프로젝트가 고정 구간의 상태 이름을 직접 고쳐 두었으면 sync 가 충돌로 멈춘다 — 이 버전 문장으로 받고, 프로젝트 상태 이름은 D3 대응표로 옮긴다

## [0.12.1] - 2026-11-25

### Changed

- adopt·sync 승인 게이트: 보기가 2~4개로 닫히는 결정은 선택창으로 묻는다 — adopt 는 harness·고침/그대로·출고(추천 표시 없이, 「정하지 않음」 늘 포함)·specs 레포 등, sync 는 충돌 선택지. 승인은 앞 답을 다 받은 뒤 따로. 글로 받을 답과 선택창이 없는 환경은 텍스트, 선택창 취소·「기타」는 승인이 아니다

## [0.12.0] - 2026-11-25

### Added

- task-coordinate §7: 채택 전 명세 함께 확인 — `spec-check.md`(명세 대조 · 기준에 없던 해석 · 과하게 들어간 것 후보)를 쓰고 사용자와 한 항목씩 정한다. 경량 경로는 뒤 두 절만
- AGENTS.md 작업 플로우 6단계: 판정 → 명세 확인 → 게이트 ①. 채택 전 수정은 게이트 ① 수정 라운드 방식이되 머지하지 않고, 미룬 확인은 handoff 필수 후속 항목으로
- bundle: 자식 코디가 자식 명세로 spec-check, 묶음 코디는 통합 확인에서 어느 자식도 맡지 않은 체크포인트 줄을 찾는다

### 재감사

- `AGENTS.md` 머리(D1)에 요구사항·방향 문서가 적혀 있는지 본다 — spec-check 의 명세 줄이 그 문서를 가리킨다
- 프로젝트가 비슷한 확인 절차를 고정 구간에 먼저 넣었으면 sync 가 충돌로 멈춘다 — 이 버전 문장으로 받고, 프로젝트 고유 문서 이름은 D1 로 옮긴다
- 게이트 ① 앞에 사용자 대화 단계가 생긴다 — sync 시점에 게이트 ① 직전·진행 중인 일감이 있으면 그 일감부터 적용할지 사용자에게 묻는다

## [0.11.1] - 2026-11-25

### Changed

- task-coordinate §2·§5: 코디가 만든 구현·리뷰 worktree 는 생성 직후 상위를 작업 worktree 로 지정한다(선택 → 필수). 실패는 경고만, 능력 없는 매핑이면 공백
- task-coordinate §4·§5: 따로 만든 리뷰 worktree 는 그 라운드 판정 뒤 지운다 — task-finish 까지 사이드바에 쌓이지 않게
- corral 매핑 「git 으로 만든 worktree 의 상위 표시」: 「하고 싶을 때만」 → 코디가 만든 worktree 는 반드시, 독립 작업은 루트
- task-start(bundle): 매핑 절 이름 참조를 실제 제목으로 고침

### 재감사

- 리뷰 worktree 를 따로 만들게 하는 프로젝트 설계(`defaults.md`·슬롯)가 있으면 「라운드 판정 뒤 지운다」와 맞는지 본다
- corral 이 아닌 매핑은 상위 지정이 공백이다 — 그 도구에 부모 지정 명령이 있으면 매핑을 보강할 후보로 적는다

## [0.11.0] - 2026-11-16

### Removed

- **`l3` 모듈과 그 문장 전부** — corral 식 출고(release 브랜치·PR 모으기·태그)를 전제한 19구간과 `task-pr.sh` 분기. paddock 은 출고 방식을 정하지 않는다

### Added

- 설계 슬롯 `D17`(task-close 머리) — 사용자가 고른 출고 방식과 그 방식이 맡는 단계. 「없음」이면 task-close 그대로
- adopt: 출고 대화 — 지금 방식을 찾아 확인하고, 없으면 옵션 2~4개를 제안한다. 「정하지 않음」도 선택지. 고른 방식의 스킬·스크립트는 프로젝트 소유(`references/release-options.md` 는 예시 목록)

### 재감사

- 새 슬롯 `D17`: 지금 출고 방식을 확인해 적는다. 따로 없으면 「없음 — 아래 절차 전부」
- `PADDOCK_MODULES` 에 `l3` 가 있으면 지운다(남아 있어도 깔리는 것은 없다)

## [0.10.1] - 2026-11-03

### Changed

- task-coordinate §2: 정적 검사는 알려진 우회만 막는 방어선이고 보증은 실제 실행 관문이라는 원칙
- D3 힌트·adopt: 슬롯에 코디의 전이 시점을 적지 않는다 — 원본은 task-coordinate §1·§4·§5 첫 줄

### 재감사

- task-start D3 에 코디의 전이 시점이 적혀 있으면 지우거나 task-coordinate §1·§4·§5 첫 줄과 맞춘다

## [0.10.0] - 2026-11-03

### Added

- adopt 감사: 기존 스킬의 산출물 경로 칸 — `specs-repo` 를 켰는데 레포 안에 쓰면 돌리기/그대로를 게이트에 올리고, 승인되면 경로 문장만 고친다
- adopt 감사: 기존 내용의 공개 위험 — 추적 문서·에이전트 파일에서 홈 경로·사용자 이름·비공개 레포 이름·토큰 모양을 찾아 파일:줄·종류만 보고한다
- adopt 승인 게이트: 「답할 것」 — 보고 항목에서 올린 결정만 번호를 달아 적는다

### 재감사

- 이미 깐 레포: 옮겨 둔 기존 스킬에서 레포 안 산출물 경로를 찾아 돌릴 안을 낸다. `adopt` 의 `references/audit.md` 「공개 위험」 명령을 대상에서 돌려 파일:줄·종류만 보고한다

## [0.9.0] - 2026-11-03

### Removed

- **L2 능력 『게이트 알림』(`notify.md`, corral·bare·orca)과 그 호출을 뺀다** — task-coordinate·bundle·task-start·adopt 가 0.6.0 문장으로 돌아간다. 효과음은 어느 pane 이 멈췄는지 알려 주지 못한다. 레포 등록 확인과 `delivery.md` 는 그대로다

### 재감사

- 0.7.0·0.8.0 을 깐 레포: `notify.md` 가 없어진다. 프로젝트 스킬·문서가 『게이트 알림』을 부르면 그 문장을 지운다

## [0.8.0] - 2026-11-02

### Added

- **L2 매핑 `orca`** — `PADDOCK_HARNESS=orca`. 보장 수준은 Orca 1.4.223 의 공개 계약을 읽은 결과다(요구 명령·기능 토큰은 실행 중인 앱과 대조, 워커 기동은 미실행). 본문 전달은 관측(`--wait-submit`·`--retry-request`), pane 세대는 공백, 완료 보고는 활성 시도 id 대조까지 증명
- `capability-check runtime --tool orca` — 명령은 `agent-context` 레지스트리와, 기능 토큰은 `status` 광고와 대조. 시험용 `--registry`
- adopt: 터미널 제어 도구 점검에 `orca`

### 재감사

- Orca 를 쓰는 레포: harness 를 `orca` 로 바꿀지 정한다(모듈·harness 변경은 sync). 바꾸면 앱을 띄운 상태에서 `capability-check runtime --tool orca` 를 돌린다

## [0.7.0] - 2026-11-02

### Added

- **L2 새 능력 『게이트 알림』(`notify.md`, corral·bare)** — 코디가 사용자에게 묻고 멈추기 직전에 효과음을 낸다. 들었는지 확인할 수 없어 승인 경로도 판정 근거도 아니다. OS 알림은 권한이 없으면 exit 0 인 채 안 떠 쓰지 않는다.
  corral 대체 경로는 본체의 `terminal wait --for agent-idle` + 화면 읽기
- corral 『전제 점검』에 레포 등록 확인(`repo show --repo path:`). 미등록이면 멈추고 `repo add` 를 안내, 사용자 승인 뒤 등록

### Changed

- **task-start 6단계 배달 영수증 → 새 파일 `delivery.md`** — 본체가 전달 뒤 쓰고 커밋하지 않는다. 코디가 §0 에서 읽어 요약을 `00-start.md` 에 옮기고 작업 폴더 커밋에 같이 넣는다
- task-coordinate §0: 사용자 입력을 기다리며 멈추는 모든 자리에서 『게이트 알림』(게이트 ⓪①②·bundle 게이트에는 표시도)
- adopt 보고: 레포 등록 결과·알림 시험 안내

### 재감사

- corral 을 쓰는 레포: 등록돼 있는지 `corral repo show` 로 본다. 미등록이면 사용자가 정해 등록한다
- corral·bare 모두 `notify.md` 가 새로 깔린다 — 그 명령을 한 번 돌려 소리가 들리는지 본다
- `00-start.md` 에 배달 확인값을 기대하는 프로젝트 스킬·문서가 있으면 `delivery.md` 로 바꾼다

## [0.6.0] - 2026-11-02

### Added

- **L1 스킬 `task-close` — 머지 뒤 마무리(본체 세션).** 상태 파악 → 머지(사용자 확인 뒤, merge commit) → 머지 뒤 확인(새 슬롯 `D16`) →
  인계 필수 항목 → 회고(learnings·ADR 채택) → 트래커 완료 → `task-finish.sh` 재실행·코디 pane 정리 → `close.md` 기록·보고.
  게이트 ② 뒤를 맡는 절차가 없어 사용자가 코디네이터에게 머지·배포 확인을 시키던 빈칸을 메운다. l3 를 켠 레포는 머지·회고·완료를 release 에 맡긴다
- 설계 슬롯 `D16`(task-close 3단계) — 머지 뒤 단계: 빌드 게이트·머지로 도는 CI/배포 확인·수동 배포·마이그레이션·라이브 확인·프로젝트 함정, 되돌릴 수 없는 단계 표시

### Changed

- **코디네이터는 머지하지 않는다** — task-coordinate §8: 머지 지시를 받으면 본체 `task-close` 로 넘긴다고 답한다. 정리 보고에 그 안내
- 회고(learnings·ADR 채택)가 l3 와 무관하게 `task-close` §5 에서 일어난다 — learnings README·ADR README·task-coordinate 의 「채택 = 출고 회고(release §4)」를
  l1 문장 + l3 구간(「출고를 쓰면 release §4」)으로 나눴다. 완료 전이도 같은 방식(task-coordinate 머리·bundle.md)
- `handoff-main.md` 에 「머지 뒤 확인할 것」·「필수 후속 항목」 — task-close 3·4단계가 읽는다
- `task-pr.sh`: l3 를 끈 레포는 마지막 안내에 「머지와 머지 뒤 마무리는 본체 세션의 task-close」
- AGENTS.md 지도: 작업 흐름 표에 8 「머지 뒤 마무리」, 스킬 파일·「어디를 고치나」에 task-close. l3 의 출고 줄은 번호 없이
- adopt: 기존 머지·배포·마무리 스킬은 task-close 와 겹침 — 프로젝트 단계는 D16 으로, 기존 스킬은 「대체됨」

### 재감사

- **새 슬롯 `D16`** — 이 프로젝트의 머지 뒤 단계를 채운다. 기존 마무리·배포 스킬(예: 머지 뒤 빌드·배포·마이그레이션·완료 전이를 하는 프로젝트 스킬)이 있으면
  그 단계를 D16 으로 옮기고 기존 스킬을 지울지 사용자에게 묻는다. 없으면 「머지 뒤 단계 없음 — 4단계로」
- 코디네이터에게 머지를 시키던 습관이 있으면 바뀐다 — 머지는 본체 `task-close` 가 확인 뒤에 한다
- 쌓여 있는 `learnings-proposal.md`·`adr-draft-*.md`(l3 를 끈 레포는 채택 자리가 없었다)는 다음 task-close 회고에서 같이 볼지 정한다
- (bundle) bundle.md 6 의 5 이름이 「출고 중 수정」→「열린 묶음 PR 수정」으로 바뀌었고 l3 와 무관해졌다 — 프로젝트 문서가 옛 이름으로 가리키면 맞춘다.
  묶음 `handoff-main.md` 에 「머지 뒤 확인할 것」·「필수 후속 항목」이 더해졌다
- learnings 90일 재검토 자리가 task-close 회고가 됐다 — 사용자 요청 때 하던 프로젝트는 그대로 해도 된다

## [0.5.0] - 2026-11-01

### Added

- **`.agents/agent-tools.md`(L1, 고정)** — 에이전트 도구(Codex·Grok·Claude)마다 계정 카탈로그 확인·사용량 확인·기동 확인에서 보이는 것·첫 사용 화면.
  「리뷰어 사용 불가 시 자동 전환」·「외부 서치 한도 소진 시 생략」이 「선택한 매핑을 따른다」고 넘기던 명령이 어느 매핑에도 없었다 —
  harness 가 아니라 에이전트 도구에 딸린 명령이라 매핑 대신 이 파일에 둔다. 절이 없는 도구는 「확인 실패」로 다룬다

### Changed

- `defaults.rules.md`: 카탈로그·사용량·외부 서치 한도 확인 방법을 `agent-tools.md` 로 가리킨다
- task-start 3단계: 기동 전 가용성 확인 방법을 `agent-tools.md` 로, 결과를 `00-start.md` 에 한 줄
- adopt: 지정 리뷰어 후보를 계정 카탈로그로 대조해 「없음」이면 제안하지 않는다. 검증 단계에서 도구마다 카탈로그·사용량을 한 번 돌려 보고하고,
  사람이 할 일에 첫 사용 화면(trust) 치우기와 Codex `check_for_update_on_startup = false` 제안
- AGENTS.md 지도: 스킬 파일 줄·「어디를 고치나」 표에 `agent-tools.md`

### 재감사

- `defaults.md` 의 지정 리뷰어(코드 리뷰 ①)와 경쟁 상대 모델이 계정 카탈로그에 있는지 `agent-tools.md` 로 한 번 대조한다 —
  「없음」이면 그 행을 「일시 중지」로 두거나 다른 도구를 ① 로 바꿀지 사용자에게 묻는다
- Codex 를 쓰는 기계면 `~/.codex/config.toml` 에 `check_for_update_on_startup = false` 를 제안한다(사용자 전역 설정 — 쓰지 않는다)
- `defaults.rules.md` 의 카탈로그·사용량 문구가 바뀌었다 — Codex 로그 읽는 법은 `agent-tools.md` 로 옮겼고, 「카탈로그가 확인 실패여도 사용량은 따로 본다」가 규칙에 생겼다
- task-start 3단계에 「가용성 확인 결과를 `00-start.md` 에 한 줄」이 새 절차로 생겼다 — 프로젝트 스킬이 00-start 형식을 따로 정했으면 맞춘다
- 프로젝트 문서가 리뷰어 가용성 확인 명령을 따로 적어 두었으면(설계 슬롯·rules·learnings) `agent-tools.md` 와 겹치는지 보고, 다르면 되돌려 보내기 후보

## [0.4.0] - 2026-10-30

### Changed

- **L2 매핑 형식 — 도구마다 폴더 하나, 능력마다 파일 하나.** `.agents/harness/<도구>.md` 한 파일이
  `<도구>/00-mapping.md`(전제·보장 요약·필드 경로·능력 → 파일 목차) · `<도구>/<능력>.md`(능력 11개) · `<도구>/commands.md`(선언)로 나뉜다.
  코디네이터는 시작 때 `capabilities.md` + `00-mapping.md` 만 읽고, 능력 파일은 그 능력을 쓸 때 연다 — corral 기준 시작 때 읽는 양 약 75KB → 약 18KB
- `capabilities.md` 를 둘로 — 코디용(매핑 선택·보장 어휘·능력 목록 표·판정표 반영)과 `contract.md`(네 증명 대상·선언 규칙·표기 허용 목록·도구 무관 사실 H1~H8).
  능력 목록 표에 「파일」 칸이 생겼다
- `capability-check.mjs`: 깔린 매핑 = `00-mapping.md` 가 있는 폴더. `names` 는 표의 행마다 능력 파일과 그 절 제목을, `shape` 는 능력 파일마다 모양을,
  `runtime` 은 `commands.md` 의 선언과 폴더 전체 본문을 대조한다. 선언 블록이 `commands.md` 밖에 있으면 불일치. `--mapping` 뒷문은 폴더를 받는다
- 절차 문서(AGENTS.md·validation·task-coordinate)가 가리키는 매핑 경로를 `<도구>/` 로, 「능력 계약 H<n>」을 `contract.md H<n>` 으로

### 재감사

- 프로젝트 문서(설계 슬롯·rules·프로젝트 스킬·learnings)가 `.agents/harness/<도구>.md`(예: `corral.md`)나 그 안의 절을 가리키면
  `.agents/harness/<도구>/` 의 해당 파일(목차는 `00-mapping.md`)로 맞춘다
- 「능력 계약 H<n>」·`capabilities.md H<n>` 으로 도구 무관 사실을 가리키는 프로젝트 문서가 있으면 `contract.md H<n>` 으로 맞춘다
- 0.3.0 의 `<도구>.md` 를 고친 프로젝트는 sync 가 그 파일을 충돌로 멈춘다 — 고친 내용을 새 능력 파일 자리에 옮길지(되돌려 보내기 후보) 판단한다

## [0.3.0] - 2026-10-29

### Added

- `paddock-render sync` — 이미 들인 대상을 새 버전·바뀐 config 로 맞춘다. 대상 manifest 해시를 지난 렌더로 쓰는 3-way:
  손대지 않은 고정부·링크는 갱신, 설계 슬롯 내용은 ID·순번으로 옮김, 빠진 파일은 지움. 프로젝트가 고친 고정부·고아 슬롯은 충돌로 멈추고 아무것도 쓰지 않는다.
  쓰다가 실패하면 lock 을 바꾸지 않고 exit 1, 버전을 내리는 sync 는 `--allow-downgrade` 로만
- `sync` 스킬 — 버전 비교 → 계획(`sync --dry-run`) → 재감사(새 슬롯·바뀐 seed·CHANGELOG 「재감사」·새 변수) → 승인 게이트 → 쓰기 → 검증·이력.
  충돌은 사유별 선택지로 보이고, 끝에 프로젝트 learnings 중 일반적인 것을 paddock 에 되돌려 보낼 초안을 낸다(생성은 승인 뒤)
- config `PADDOCK_SKIP` — 깔지 않기로 한 경로(레포 상대). render·sync 가 따른다(manifest 를 손으로 고치면 다음 sync 가 되살린다)
- `paddock-render version`, `paddock-check` 의 플러그인 버전 알림(대상이 낮을 때)
- 시험 `scripts/sync-test.sh`(변이 대조) · `scripts/upgrade-test.sh`(지난 태그 → 작업 트리 실제 갱신)

### Changed

- `PADDOCK_VERSION` 은 render 가 플러그인 버전으로 쓴다 — config 의 값은 지난 렌더의 버전
- 게이트 ② 이름 「출고 승인」 → 「PR 생성 승인」 (번호 ② 는 그대로). 출고(L3)를 켜지 않은 구성에도 맞는 이름
- adopt: 모듈·harness 바꾸기를 sync 도구로 한다(0.2.0 은 「미구현」으로 멈췄다). 깔지 않을 항목은 `PADDOCK_SKIP` 으로

### 재감사

- 게이트 ② 를 「출고 승인」으로 부르는 프로젝트 문서(설계 슬롯·rules·프로젝트 스킬)가 있으면 「PR 생성 승인」으로 맞춘다
- 0.2.0 adopt 가 manifest 에서 행을 지워 깔지 않은 항목(예: `.claude/agents`)이 있으면 config `PADDOCK_SKIP` 에 그 경로를 더한다 — 없으면 sync 가 그 자리를 충돌로 낸다

## [0.2.0] - 2026-10-29

### Added

- `adopt` 스킬 — 감사(신규·기존·재적용) → 분석 → 설계 → 승인 게이트 → 생성 → 검증. 기존 지침은 지우지 않고 옮긴다. 설계 기록 `.paddock/design.md`
- `bin/paddock-render`(render·apply) · `bin/paddock-check` — 결정적 렌더·들이기(기존 파일을 덮지 않음, seed 보존)·drift 검사. 대상 상태 `.paddock/`(config·manifest·design)
- 자산 표기 `paddock:module` 구간·모듈 폴더, 설계 슬롯 D1~D15, 파생 변수 `TASK_NAME`·`TASK_REF`·`BUNDLE_NAME`·`BUNDLE_REF`(일감 ID 없는 프로젝트 지원)
- L1 자산 — task-start·task-coordinate 스킬, 리뷰어 역할, `defaults.rules.md` + seed `defaults.md`, `scripts/task-pr.sh`·`task-finish.sh`, 모듈 `bundle`
- L2 자산 — harness 능력 계약 `capabilities.md`·`capability-check.mjs`, 매핑 `bare`·`corral`, corral 세션 정리 훅(후보 출력만)
- 시험 `scripts/render-test.sh`·`scripts/l1-tests/`, 트리거 eval `evals/`

## [0.1.0] - 2026-10-28

### Added

- 플러그인·마켓플레이스 매니페스트 (`paddock@paddock`)
- L0 자산: `AGENTS.md` 지도 틀, `CLAUDE.md`, `.agents/` 원본 + `.claude/` 심링크, rules 스텁(writing·coding)과 완료 원칙(validation), learnings·ADR 형식, gitleaks pre-commit 훅, `.gitignore` 조각
- `templates/codex-agent.toml` — 역할 포인터 틀
- 자산 계약 `assets/README.md` — 층, 표기 규약(`{{VAR}}`·fixed·seed·design·module), 변수 표, 복사 규칙
- `scripts/check.sh` — 자산 계약·공개 안전 검사
