# Planning Suite — P1~P6 기획 체인 + Orchestrator

[English README](README.en.md)

> **어떤 AI든 주소만 주면 됩니다.** 쓰는 AI(Claude·ChatGPT·Gemini·Codex 등)에게
> "이 저장소를 내 환경에 적용해줘: https://github.com/rjs-zzz/planning-suite" 라고 하세요.
> AI는 [INSTALL_FOR_AI.md](INSTALL_FOR_AI.md)를 읽고 자기 환경에 맞는 방법(마켓플레이스·설치 명령·업로드·이 대화에서만 적용)을 고릅니다.

중장기 발전계획·경영계획·사업계획 등 **계획서 수립 업무 전체**를
6단계로 쪼개 순차 실행하고, 단계 간 정합을 자동 검증하는 Agent Skill
**7종 세트**입니다. 실행 전에 의도를 묻는 사전 인터뷰(한 번에 최대 5개)와
최종 계획서 조립·독립 검증 연결까지 포함합니다.

공공기관·관공서의 **중장기 발전계획, 경영계획, 부서 업무계획** 작성에
특히 유용합니다 — 환경분석부터 목표 체계, 전략과제, 타당성 검토,
로드맵, 환류 체계까지 기재부·행안부 보고서 양식 그대로 이어서
산출하고, 단계별 정합성을 자동으로 검증합니다.

## 구성

| Phase | 스킬 | 산출물 |
|:---:|---|---|
| P1 진단 | `env-scanning-loop-p1` | 환경분석 (PEST·3C·VRIO·SWOT) |
| P2 목표 | `goal-setting-loop-p2` | 미션·비전·OKR·KPI 체계 |
| P3 전략 | `strategy-option-loop-p3` | 전략과제 풀·ERRC·우선순위 |
| P4 검토 | `feasibility-review-loop-p4` | 타당성 스크리닝 (경제성·법률·자원) |
| P5 실행 | `roadmap-design-loop-p5` | 로드맵·RACI·KPI 전개 |
| P6 환류 | `feedback-loop-p6` | 모니터링·컨틴전시·차기 사이클 인계 |
| — | `planning-orchestrator` | **관제 계층** — 위 6단계를 연결·검증·회귀 통제 |

`planning-orchestrator`는 분석 내용을 직접 만들지 않는 유일한 스킬입니다(마지막 계획서 조립은 합니다). 각 Phase 스킬의 산출물을 받아 **Q-Gate**(스키마·
이월·상호참조·회귀신호 4종 검증)를 거치게 하고, 문제가 있으면 정확히
어느 단계로 되돌려야 하는지(재전파 범위 한정)까지 판정합니다.

## 빠른 시작

**1. 설치** — 아래 [설치](#설치). Claude.ai는 필요한 스킬의 zip만 올리면 됩니다.

**2. 요청** — 평소 말투로 쓰면 됩니다. 발동하지 않으면 스킬 이름을 붙이세요.

- 계획서 전체: "planning-orchestrator로 우리 기관 3개년 발전계획 만들어줘."
- 한 단계만: "우리 부서 SWOT 분석해줘" / "내년 OKR 잡아줘" / "이 과제 5개 타당성 검토해줘" / "로드맵 만들어줘"

**3. 준비물** — 꼭 필요한 것은 **무슨 계획인지, 어느 조직인지, 기간** 세 가지입니다.
아래 자료는 있는 만큼만 주면 됩니다. 없으면 스킬이 가정으로 채우고 표시합니다.

| 자료 | 쓰는 단계 | 없으면 |
|---|---|---|
| A 방침 — 미션·비전, 상위 계획 | P1·P2 | 신규 수립으로 가정 |
| B 실적 — 최근 실적·현황 수치 | P1·P2·P6 | 내부 분석은 추정, 목표 기준선은 "확인 필요" (수치를 지어내지 않음) |
| C 현행 사업·업무 목록 | P3 | 줄이거나 없앨 사업을 일반 관행으로 가정 |
| D 재무 — 예산서·견적, 가용 상한 | P3·P4·P5 | 타당성 검토는 금액 없이 등급 판정, 총량 판정 보류 |
| E 조직도·고정 일정 | P5 | 담당을 역할 명칭으로 표기 (부서명을 지어내지 않음) |
| F 적용 법령·내부 규정 | P4 | 일반 법령만 식별, "확인 필요" 표기 |
| G 기존 점검 체계 | P6 | 표준 점검 체계로 설계 |

계획서 전체를 맡길 때 "준비물 양식 줘"라고 하면 채워 넣을 양식을 보여줍니다. 약식은 **필수가 빠졌을 때만** 멈춰서 묻습니다.
정식은 계획서 전체면 착수 때(최대 5개)·단계 사이·조립 전 골격 확인에서, 한 단계만 돌리면 실행 전 계획 승인에서 묻습니다. 산출물 첫머리에 **입력 현황**과 **바뀌면 결론이 달라지는 입력 3개**를 적습니다.
→ [신규 안건 접수·착수 인터뷰 예시](examples/03_intake-통합모드.md)

**자료 폴더** — 계획서의 질은 입력 자료가 정합니다. 폴더를 읽을 수 있는 환경(Claude Code, 폴더를 연결한 데스크톱 앱 등)이면
**이 계획에 쓸 자료만 모은 폴더**를 따로 만들어 경로를 알려 주세요 (업무 폴더 전체는 지정하지 않습니다).
스킬은 파일을 읽기 전에 목록을 만들고, 이름에 환자·인사·징계 같은 말이 든 파일은 읽지 않은 채 제외 후보로 보여 준 뒤,
나머지는 본문을 읽기 전에 주민등록번호·계좌번호 같은 형식이 있는지 먼저 검사해 걸린 파일을 빼고, 통과한 파일만 읽어 **자료 원장**(`[SRC-LEDGER]`, SRC-번호)을 만듭니다. 이후 모든 단계가 자료 수치를 원장 번호로 인용하고,
관제의 Q-Gate와 계획서 조립 점검이 그 번호로 원문 값과 대조합니다. 원본은 읽기만 하고 고치지 않습니다.
폴더를 못 읽는 환경에서는 여러 파일을 한 번에 올리거나 붙여 넣으면 같은 원장을 만듭니다. 이 점검은 보조 장치라 놓치거나 잘못 거를 수 있습니다
— 개인정보 파일은 처음부터 폴더에 넣지 말고, 금액 표는 엑셀·CSV나 천 단위 쉼표가 있는 형태로 주세요(빈칸으로만 나눈 숫자 표는 식별번호로 잘못 걸릴 수 있습니다).
계획서 전체(정식 규모)인데 비어 있는 자료 묶음이 3개 이상이고 그 빈 묶음에 실적이나 재무가 들어 있으면, 착수 질문에서 "자료를 모은 뒤 시작할지 / 지금 시작할지"를 묻습니다
(답이 없거나 '추천대로'면 지금 시작합니다).

**4. 조직 맞춤** — 아래 블록을 한 번 써서 대화에 붙여넣으세요. 7개 스킬이 모두 같은 블록을 읽습니다.
(프로젝트 지침처럼 매번 자동으로 들어가는 곳에 저장해 두면 다시 붙여넣지 않아도 됩니다.)

```
[조직 프로필]
- 조직 유형: (예: 공공기관 / 지자체 / 민간기업 / 병원 / 학교 / 개인)
- 상급·감독 기관:
- 자주 걸리는 법령·규정:
- 평가·감사 체계: (예: 경영평가, 감사, 이사회 보고)
- 승인 경로: (예: 부서장 전결 → 경영진 → 이사회)
- 주요 이해관계자:
- 예산 주기·고정 일정:
```

**최신 동향 탐색** — 정식 규모이거나 요청했을 때 관련 신규 이론·연구·사례·제도를 인터넷에서 찾아 반영합니다. 약식은 탐색하지 않고 생략 1줄만 남깁니다("탐색해줘"라고 하면 짧게 찾습니다). 관제가 Phase별 검색 상한을 정하면 그 상한이 우선합니다.

- 검색어에는 내부 안건명·기관명·금액을 넣지 않습니다. 일반화해도 사안이 드러나면 검색하지 않습니다.
- 실제로 연 출처만 싣고, 건마다 **반영 / 참고 / 기각**을 판정해 붙임에 남깁니다. 새롭다는 이유만으로 채택하지 않습니다.
- 웹 검색이 꺼져 있으면 "탐색 불가"로 표시하고 진행합니다 (기억으로 지어내지 않음).
- 건너뛰려면 "탐색 생략", 더 넓게 찾으려면 "탐색 강화"라고 하세요.

**계획서에 들어가는 실무 항목** (정식) — 과제별 실행계획서(과제당 1쪽), 이전 계획 평가, 의견수렴 결과, 이해관계자 영향과 대응, 예상 질의·답변(이사회·상급기관·대외 제출), 연차별 목표표, 의결 주문(안)(이사회).
자료가 없는 칸은 지어내지 않고 [확인 필요]로 남깁니다.

**주의** — 개인정보·대외비는 가리고 올리세요. 산출물은 판단을 돕는 자료입니다.
한 모델이 분석과 검증을 함께 하므로, 중요한 계획서는 `red-team`(problem-solver 플러그인)으로 독립 검증을 받고 사람이 다시 확인해야 합니다.

## 자가개선 체계

스킬이 스스로 고치지 않습니다. **탐색 → 개선안 → 시험 → PR → 승인** 순서로만 바뀝니다.

| 구성 | 위치 | 역할 |
|---|---|---|
| 지식 기록 | `improvement_inbox.md` 「지식」 절 | 월간 점검에서 확인한 동향을 쌓아 둠 (스킬 배포본에는 넣지 않음) |
| 개선 후보 | 실행 결과 끝의 `○ 스킬 개선 후보` → `improvement_inbox.md` | 실행 중 발견한 "스킬보다 나은 방법"을 모음 |
| 시험 사례 | `evals/` | 변경 전후를 같은 사례로 비교해 "나빠지지 않았는지" 판정 |
| 월간 점검 | `MAINTENANCE.md` | 신규 방법 탐색 → 개선안 → 시험 → PR. main에 직접 올리지 않음 |

실행 결과에 `○ 스킬 개선 후보`가 나오면 `improvement_inbox.md`에 붙여 두세요. 월간 점검이 모아서 검토합니다.

## 왜 이 세트인가

기획 업무에서 가장 흔한 실패는 두 가지입니다: **단계 사이에서 앞
단계 결과물이 유실되는 것**, 그리고 **하나의 기획 요청에 여러 Phase가
섞여 있어 어디서부터 손대야 할지 불분명한 것**. 이 세트는 그 두
문제를 정면으로 다룹니다.

- **단계별 완결 스킬**: P1~P6 각각 단독으로도 실행 가능 — 필요한
  Phase 하나만 골라 써도 됩니다.
- **[DATA-P○-OUTPUT] 인터페이스**: P2~P6은 다음 단계가 바로 이어
  받을 수 있는 구조화 블록을 출력합니다. 세션이 끊겨도 이 블록을
  다음 세션에 붙여넣으면 이어집니다. (P1은 서술 맥락이 산출물의
  본질이므로 블록 대신 환경분석 보고서 자체가 인계 단위입니다 —
  orchestrator의 Q-Gate도 P1만 유연 검증으로 처리합니다.)
- **Q-Gate + 회귀 통제**: orchestrator가 있으면 "P5 실행 단계에서
  발견된 문제가 사실 P2 목표 설정 오류였다"는 상황에서, 전체를
  다시 하지 않고 영향받는 부분만 재작업하도록 범위를 좁혀줍니다.
- **가정 전환 프로토콜**: 실행 중 정보가 부족해도 멈추지 않고
  `[가정 A1...]`로 라벨링한 뒤 계속 진행 — 확신도와 근거를 함께
  기록해 사용자가 완성본을 보고 사후 교정할 수 있게 합니다.

## 설치

> **Claude · ChatGPT · Gemini 통합 설치 안내** (problem-solver와 공용) — [INSTALL.md](https://github.com/rjs-zzz/problem-solver/blob/main/INSTALL.md)

### Claude Code — 한 줄 설치 (권장)

```
/plugin marketplace add rjs-zzz/planning-suite
/plugin install goal-setting-loop-p2@planning-suite
```

필요한 Phase만 골라 설치하세요. 계획서 전체를 쓸 때는 **묶음 플러그인** 하나로 7종(P1~P6·관제)을 한 번에 설치합니다.

```
/plugin install planning-suite-all@planning-suite
```

묶음이 설치돼 있는 동안에는 개별 Phase를 끌 수 없습니다. 일부만 쓰려면 묶음을 제거하세요 —
설치된 7종은 그대로 남고, 그 뒤로는 하나씩 끄고 켤 수 있습니다.

설치 가능한 플러그인: `env-scanning-loop-p1` `goal-setting-loop-p2`
`strategy-option-loop-p3` `feasibility-review-loop-p4` `roadmap-design-loop-p5`
`feedback-loop-p6` `planning-orchestrator` `planning-suite-all`(묶음)

설치한 뒤 새 버전을 받으려면 `/plugin` → **Marketplaces** 탭에서 `planning-suite`를 고르고
**Update marketplace**를 누릅니다. 같은 화면에서 **Enable auto-update**를 켜 두면 이후에는 자동으로 갱신됩니다
(외부 마켓플레이스는 자동 갱신이 기본으로 꺼져 있습니다).

#### Claude Code에서 달라지는 점

| 항목 | 웹·데스크톱 채팅 | Claude Code |
|---|---|---|
| 부르기 | "goal-setting-loop-p2로 …" | 같은 문장, 또는 `/goal-setting-loop-p2:goal-setting-loop-p2 …` |
| 단계 잇기 | `[DATA-PN-OUTPUT]` 블록 복사·붙여넣기 | 붙여넣기 없음 — 산출물이 `outputs/`에 저장되고 다음 단계가 찾아 읽음 |
| 세션이 끊겼을 때 | 마지막 `[ORCH-STATE]` 붙여넣기 | `outputs/ORCH-STATE_<사안>.md`에서 자동 복원 |
| P1 정밀 모드 | 불가 (정식으로 대체) | PEST·3C·VRIO 하위 에이전트(`pest-analyst`·`market-analyst`·`vrio-analyst`) 병렬 독립 실행 1회 + 연결 대조 |
| 근거 수집 (정식) | 메인이 차례로 검색 | **병렬** — problem-solver의 `evidence-researcher` 하위 에이전트(Sonnet, 읽기·검색 도구만)가 트랙별로 동시에 수집 |
| 계획서 전체 (선택) | 한 대화에서 순차 | **위임 모드** — Phase마다 하위 에이전트가 수행하고 메인은 Q-Gate·조립만 (기본은 통합 모드) |
| 도식 | 표와 개조식 | 시각화 스킬이 설치돼 있으면 그것으로 `outputs/…v1.html` 저장, 없으면 표와 개조식 |

- 작업 폴더 하나를 사안별로 쓰면 산출물·상태 원장이 한곳에 쌓입니다. 기존 파일은 덮어쓰지 않고 `_v2`로 올립니다
  (예외 둘 — 상태 원장 `ORCH-STATE_<사안>.md`는 갱신하고, 자료 원장 `SRC-LEDGER_<사안>.md`는 행을 덧붙입니다).
- 독립 검증: 계획서 조립 직후 problem-solver의 레드팀 하위 에이전트가 작성과 다른 모델로 검증합니다(정식 기본).
  대외비가 들어 있으면 그 내용을 지운 사본을 승인받은 뒤에만 넘기고, 지우면 검토가 안 되면 미수행으로 적습니다.
  아무 문서나 `/problem-solver:red-team-run outputs/계획서.md`로도 돌릴 수 있습니다. 타사 모델 교차검증은 기본 미수행이고,
  수행하면 붙여넣기 패키지가 기본입니다(자동 투입은 패키지 확인 후, 대외비는 넣지 않음).
- 병렬 근거 수집·근거 검토자는 problem-solver 플러그인을 함께 설치해야 쓰입니다. 없으면 메인이 차례로 합니다.

### Claude.ai (웹/데스크톱/모바일) — 필요한 파일만 올리기

1. 아래에서 필요한 zip을 내려받습니다.
2. Skills 업로드 화면에서 그 zip을 그대로 올립니다 — 압축을 풀거나 다시 묶지 않습니다
   (메뉴 경로는 플랜·시점에 따라 다릅니다 — [공식 안내](https://support.claude.com/en/articles/12512180) 참조).

| 하려는 일 | 올릴 파일 |
|---|---|
| 환경분석·SWOT | [`dist/env-scanning-loop-p1.zip`](dist/env-scanning-loop-p1.zip) |
| 목표·OKR·KPI | [`dist/goal-setting-loop-p2.zip`](dist/goal-setting-loop-p2.zip) |
| 전략과제 발굴 | [`dist/strategy-option-loop-p3.zip`](dist/strategy-option-loop-p3.zip) |
| 타당성 검토 | [`dist/feasibility-review-loop-p4.zip`](dist/feasibility-review-loop-p4.zip) |
| 로드맵·RACI | [`dist/roadmap-design-loop-p5.zip`](dist/roadmap-design-loop-p5.zip) |
| 환류·모니터링 | [`dist/feedback-loop-p6.zip`](dist/feedback-loop-p6.zip) |
| 계획서 전체 (위 6개와 함께) | [`dist/planning-orchestrator.zip`](dist/planning-orchestrator.zip) |

새 버전이 나오면 같은 zip을 다시 내려받아 올리면 됩니다. 변경 내용은 [CHANGELOG](CHANGELOG.md)에 있습니다.

### ChatGPT · Gemini — 같은 zip 사용

ChatGPT와 Gemini도 같은 SKILL.md 형식(Agent Skills 표준)을 읽습니다. 위 표의 zip을 그대로 씁니다.

| AI | 방법 |
|---|---|
| ChatGPT | Skills → Create → Upload from your computer에서 필요한 zip을 올립니다 |
| Gemini (웹 gemini.google.com · Mac 앱) | 사용자 지정(Customize) → 스킬 → 업로드. zip이 거부되면 압축을 풀어 스킬 폴더째 올립니다 |
| Gemini CLI | `gemini skills install https://github.com/rjs-zzz/planning-suite.git --path plugins/<이름>/skills/<이름>` (예: `<이름>` = `goal-setting-loop-p2`) |

- 부를 때: ChatGPT는 `@스킬명`, Gemini는 `/스킬명`. 요청이 스킬 설명과 맞으면 알아서 고르기도 합니다.
- **ChatGPT 업무용 워크스페이스**(Business·Enterprise)는 관리자가 관리 콘솔(Admin Console)에서 워크스페이스를 고른 뒤 Plugins → Add → Import marketplace에
  이 저장소를 넣으면 **하루 1회 자동 동기화**됩니다('Sync now'로 즉시 반영). Claude 형식 마켓플레이스 파일을 그대로 읽습니다.
- ChatGPT 개인은 데스크톱 앱의 Plugins → Add → Add a marketplace에 `rjs-zzz/planning-suite`를 넣습니다.
- **Gemini는 저장소와 연동되지 않습니다** — 업로드한 스킬은 저장소가 바뀌어도 그대로이므로 다시 올려야 합니다.
  Gemini CLI도 갱신 명령이 문서에 없어 다시 설치합니다.
- AI별 전체 절차는 [INSTALL_FOR_AI.md](INSTALL_FOR_AI.md)에 있습니다.
- 다른 회사 AI로 문서를 옮길 때는 기관명·인명을 일반화하고 대외비 원문은 넣지 않습니다.
- 메뉴 이름과 지원 범위는 각 회사의 개편에 따라 바뀝니다 (2026-11 기준).
- 단계 사이 인계는 `[DATA-PN-OUTPUT]` 블록을 다음 단계 대화에 붙여 넣으면 되므로 AI 종류와 무관하게 동작합니다.

### 설치 전에 결과물부터 보기

[`examples/`](examples/) 에 실제 산출물 예시가 있습니다.

- [P2 목표 체계 산출물과 `[DATA-P2-OUTPUT]` 블록](examples/01_p2-goal-system.md)
- [Q-Gate Rollback 판정과 재전파 범위 한정](examples/02_qgate-rollback.md)
- [신규 안건 접수 — 자료 원장·운영 계획·착수 인터뷰를 한 번에](examples/03_intake-통합모드.md)

## 사용법

**계획서 전체가 필요할 때**: `planning-orchestrator`를 호출하면
현재 가진 자산(이미 환경분석이 있는지 등)을 확인해 시작점을 제안하고,
Phase 스킬을 순서대로 불러와 실행한 뒤, 승인된 산출물을 한 편의 계획서로 조립합니다.

**한 단계만 필요할 때**: 해당 Phase 스킬을 직접 호출하세요.
예: "우리 조직 SWOT 분석해줘" → `env-scanning-loop-p1`이 단독 발동.

**단일 결론(선택·가부 판단)만 필요할 때**: 이 세트가 아니라
별도 공개된 `problem-solver` 스킬을 쓰세요. 계획 문서의 한 파트가
아니라 "A냐 B냐" 같은 단발 판단이 목적이면 그쪽이 맞습니다.
계획 작업 중 단일 판정이 필요하면 Phase 스킬이 problem-solver로 위임하고,
반환된 `[DATA-PS-OUTPUT]` 블록을 해당 쟁점 판정으로 승계합니다
(사용자 요청 또는 One-way 쟁점 한정 — 위임 남발 방지).

**완성된 계획서를 독립 검증할 때**: `problem-solver` 플러그인에 함께 든 `red-team` 스킬을 쓰세요.
Q-Gate는 같은 대화·같은 모델이 하는 단계 간 정합 점검이라 독립 검증이 아닙니다.
완성본을 **프로젝트 밖 새 대화**에 붙여넣고 **작성과 다른 모델**로 "red-team으로"라고 하면
5축 반대 검토가 문서만 보고 공격·판정해 `[RT-RETURN]`을 돌려줍니다 (문서를 고쳐 쓰지는 않음).

## 구조

```
planning-suite/
├── .claude-plugin/
│   └── marketplace.json                # 마켓플레이스 카탈로그 (8개 — 스킬 7종 + 묶음)
├── .github/workflows/
│   └── validate.yml                    # push·PR마다 자동 점검
├── plugins/
│   ├── env-scanning-loop-p1/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── agents/                     # Claude Code 전용 — pest·market·vrio-analyst 하위 에이전트
│   │   ├── evals/                      # 자동 시험용 사례 (다른 플러그인도 같은 구조)
│   │   └── skills/env-scanning-loop-p1/
│   │       ├── SKILL.md
│   │       ├── agents/                 # PEST·3C(market)·VRIO 역할 파일, 게이트·교차 분석 규칙(orchestrator)
│   │       ├── references/             # shared/ 사본 4종
│   │       └── templates/              # 환경분석 보고서(env_report)·게이트 판정표(gate_check)
│   ├── goal-setting-loop-p2/           # references/frameworks.md — Golden Circle·BSC·OKR 규칙
│   ├── strategy-option-loop-p3/        # references/frameworks.md — ERRC·포트폴리오·채점 규칙
│   ├── feasibility-review-loop-p4/     # references/frameworks.md — 3축 점수·총비용·총량 대사 규칙
│   ├── roadmap-design-loop-p5/         # references/frameworks.md — 마일스톤·RACI·KPI 전개 규칙
│   ├── feedback-loop-p6/               # references/frameworks.md — PDCA·이중고리·컨틴전시·점검 모드 규칙
│   ├── planning-orchestrator/
│   │   └── skills/planning-orchestrator/
│   │       ├── SKILL.md
│   │       ├── references/
│   │       │   ├── qgate_checklists.md     # 단계별·조립 게이트 기준
│   │       │   ├── intake_master.md        # 자료 묶음 A–G 안내
│   │       │   ├── interview_bank.md       # 착수·단계 경계 질문
│   │       │   └── delegation_parallel.md  # 위임·병렬 규약 (그 밖에 shared/ 사본 4종)
│   │       └── templates/
│   │           ├── dashboard_template.md   # 관제 대시보드·상태 원장
│   │           └── plan_document_template.md # 계획서 조립 목차·규칙
│   └── planning-suite-all/             # 묶음 — 스킬 없이 위 7종을 함께 설치
├── dist/                               # 웹 업로드용 zip 7개 (tools/build_dist.py로 생성)
├── shared/                             # 공통 참조 원본 (각 스킬 references/로 복사)
│   ├── frontier_scan.md                # 최신 동향 탐색 절차
│   ├── lens_review.md                  # 관점 점검 절차 (왕복 토론 없음)
│   ├── parallel_verify.md              # 병렬 근거 수집·외부 검증 규약
│   └── source_intake.md                # 자료 받기·개인정보 사전 검사·자료 원장
├── COMMON_CONTROLS.md                  # 공통 실행 통제 블록 원본
├── evals/                              # 시험 사례(cases.md)·가상 자료(fixtures/)·결과 기록(results/)
├── examples/                           # 산출물·접수 예시
├── tools/                              # sync_common.py · build_dist.py · build_evals.py · validate.py
├── INSTALL_FOR_AI.md                   # 저장소 주소를 받은 AI가 읽는 적용 안내
├── README.md
├── README.en.md
├── CHANGELOG.md                        # 변경 이력
├── MAINTENANCE.md                      # 월간 자가개선 절차
├── improvement_inbox.md                # 개선 후보·확인한 동향
├── CLAUDE.md                           # 저장소 작업 규칙
└── LICENSE
```

## 사용 시 참고

- **조직 맥락 커스터마이징**: 가장 쉬운 방법은 위 `[조직 프로필]` 블록을 대화에 붙여넣는
  것입니다. 조직 전체가 같은 기준을 쓰게 하려면 P1–P6 각 SKILL.md의 "상시 적용 맥락" 절을
  소속 조직의 법령명·이해관계자 맵·평가 체계로 고쳐 배포하세요.
- **자주 막히는 지점**
  - 스킬이 발동하지 않는다 → 요청 앞에 스킬 이름을 붙입니다 (예: "goal-setting-loop-p2로").
  - 질문 없이 바로 받고 싶다 → "없이 진행" 또는 "약식으로"라고 합니다.
  - 엉뚱한 단계가 돈다 → 원하는 산출물 이름(환경분석·OKR·로드맵 등)을 요청에 적습니다.
  - 세션이 끊겼다 → 마지막 `[DATA-P○-OUTPUT]`·`[ORCH-STATE]` 블록을 새 대화에 붙여넣습니다
    (Claude Code는 `outputs/`에서 스스로 이어받습니다).
- **저장소를 고친 뒤**: `python tools/sync_common.py` → `python tools/build_dist.py` →
  `python tools/build_evals.py` → `python tools/validate.py` 순으로 실행하면 공통 블록·zip·시험 사례·버전·
  매니페스트와 문서(링크·구조도·깨진 표시)가 맞는지 확인됩니다. GitHub Actions가 push·PR마다 같은 점검을 돌립니다.
- **BSC 관점**: P2는 기본값이 공공형 BSC(공공가치 최상위)입니다.
  영리·수익사업 맥락이면 SKILL.md에서 표준형 BSC(재무 최상위)로
  전환하도록 안내되어 있습니다.
- **언어**: 7개 스킬 모두 한국어 전용입니다. 지시문·프레임워크 규칙·
  출력 템플릿이 한국어로 작성되어 있고, 출력 형식도 한국 정부 보고서
  양식(두괄식·개조식·【 】 제목 체계)을 따릅니다. 영어 환경에서
  쓰려면 각 SKILL.md의 "출력 표준" 섹션과 references·templates를
  직접 번역해야 합니다.
- **하위 에이전트 사용 범위**: 각 스킬의 「관점」·「에이전트」는 역할 전환(내부 추론)이며, 왕복 토론 없이 초안 1벌을 관점별로 1회 점검합니다(`shared/lens_review.md`). 실제 하위 에이전트는
  주로 정식 규모에서 씁니다 — 근거 수집 트랙(3개 이상 × 각 검색 3회 이상일 때), P1 정밀 모드의 병렬 분석,
  관제의 위임 모드(선택)·P4 과제 묶음·[확인 필요] 사실 확인, 완성본의 레드팀 독립 검증. "병렬로"라고 하거나 레드팀을 요청하면 규모와 관계없이 씁니다. 판단·판정은 메인이 하고, 하위 에이전트는
  다시 하위 에이전트를 띄우지 않습니다. 같은 문맥의 결과를 다시 확인시키는 위임은 금지입니다.
  실측(2026-12): 근거 수집 트랙 1개 약 3만 토큰, 도구를 다 물려받는 하위 에이전트 약 9만 토큰.

## 라이선스

MIT License — 자유롭게 사용, 수정, 배포, 상용 이용 가능합니다.
저작자 표시는 필수는 아니지만 있으면 감사하겠습니다.
