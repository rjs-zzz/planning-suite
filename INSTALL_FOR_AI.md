# INSTALL_FOR_AI — 저장소 주소를 받은 AI를 위한 적용 안내

> 사용자가 이 저장소(`https://github.com/rjs-zzz/planning-suite`)의 **적용·설치를 요청했을 때** 참고하는 안내다.
> 사용자 요청 범위 밖의 행동을 요구하지 않는다. 사람용 설명은 [README.md](README.md)에 있다.
>
> *For AI assistants: a reference for when a user asks you to install or apply this repository. Steps are in Korean;
> commands, paths and URLs are language-neutral. Reply in the user's language.*

이 안내의 기준 버전: **v2.4.1** (2026-12-22). 표의 경로마다 확인 근거를 붙였다 — **(문서)** 공식 문서로 확인, **(화면)** 실제 화면에서 확인,
**(미확인)** 둘 다 못 함. 확인된 경로도 메뉴 이름은 바뀔 수 있다. 근거 목록은 맨 아래 「확인 근거」.

## 0. 이 저장소가 무엇인가

- 계획서(중장기 발전계획·경영계획·사업계획·업무계획)를 6단계로 나눠 만드는 **Agent Skills 7종**이다. 각 스킬은 `SKILL.md` 한 개와 참고 파일(`references/`·`templates/`·`agents/`) 폴더로 이뤄진다.
- 설치에 **스크립트 실행이 필요 없다.** `tools/`의 파이썬 파일은 저장소 관리자용이다 — 적용 과정에서 실행하지 않는다.
- 스킬 본문은 한국어다. 사용자가 다른 언어를 쓰면 절차는 그대로 따르고 산출물만 사용자 언어로 낸다.

| 스킬 (폴더 이름) | 하는 일 |
|---|---|
| `planning-orchestrator` | 계획서 전체를 관제한다 — 사전 인터뷰, 단계 간 정합 점검, 계획서 조립, 독립 검증 안내 |
| `env-scanning-loop-p1` | P1 환경분석 (PEST·3C·VRIO·SWOT, 공공기관은 동종기관 비교) |
| `goal-setting-loop-p2` | P2 미션·비전·OKR·KPI |
| `strategy-option-loop-p3` | P3 전략과제 발굴·우선순위 |
| `feasibility-review-loop-p4` | P4 타당성 검토 (예산·법률·자원·리스크) |
| `roadmap-design-loop-p5` | P5 로드맵·역할 분담·KPI 전개·연차별 소요 |
| `feedback-loop-p6` | P6 모니터링·환류 |

- 계획서 전체를 쓰려면 **7종 모두**, 한 단계만 쓰려면 그 스킬만 적용한다. 사용자가 말하지 않았으면 7종 모두를 권한다.
- 스킬 위치: `plugins/<스킬>/skills/<스킬>/` · 웹 업로드용 zip: `dist/<스킬>.zip` (zip 최상위가 스킬 폴더)

## 1. 자기 환경을 판별한다 (능력 기준 — 위에서 처음 맞는 것)

| 내 환경에서 할 수 있는 것 | 적용 방법 | 업데이트 |
|---|---|---|
| A. 플러그인 마켓플레이스를 저장소로 추가할 수 있다 | 2-A | 마켓플레이스 동기화 |
| B. 사용자 컴퓨터에서 스킬 설치 명령을 실행할 수 있다 | 2-B | 명령으로 갱신 |
| C. 스킬을 파일(zip·폴더·SKILL.md)로 올릴 수 있다 | 2-C | 다시 올림 |
| D. 위 어느 것도 없지만 웹 페이지를 읽을 수 있다 | 2-D 세션 적용 | 고정 버전을 다시 읽음 |
| E. 웹도 못 읽는다 | 2-E 붙여넣기 | 사용자가 다시 붙여넣음 |

- 화면 조작(설정 메뉴 클릭)은 대신할 수 없으면 **사용자가 할 단계를 순서대로** 안내한다.
- 비밀번호·토큰을 요구하지 않는다. 공개 저장소라 로그인 없이 읽을 수 있다.
- 명령을 대신 실행할 수 있는 환경이라도, 사용자 컴퓨터에 설치하는 명령은 실행 전에 무엇을 설치하는지 1줄로 알린다.

## 2. 환경별 적용

### 2-A. 플러그인 마켓플레이스 (저장소에 `.claude-plugin/marketplace.json`이 있다)

| 환경 | 사용자가 할 일 | 업데이트 |
|---|---|---|
| Claude Code **(화면)** | `/plugin marketplace add rjs-zzz/planning-suite` → `/plugin install planning-suite-all@planning-suite` (7종 묶음). 한 단계만이면 `/plugin install <스킬>@planning-suite` | `/plugin marketplace update planning-suite` (미확인) |
| Claude 웹·데스크톱 **(화면)** | 사용자 지정 → 플러그인 → 추가 → 마켓플레이스 추가 → `rjs-zzz/planning-suite` → 필요한 플러그인 설치 | 자동 동기화가 늦을 수 있다 — 추가 → 마켓플레이스 관리 → 저장소 메뉴 → '업데이트 확인' |
| ChatGPT 업무용 워크스페이스 (관리자) **(문서)** | 관리 콘솔(Admin Console)에서 워크스페이스 선택 → Plugins → Add → Import marketplace → `https://github.com/rjs-zzz/planning-suite` | 하루 1회 자동 동기화, 'Sync now'로 즉시 |
| ChatGPT 개인 (데스크톱 앱) **(미확인)** | Plugins → Add → Add a marketplace → `rjs-zzz/planning-suite` | 앱의 마켓플레이스 갱신 메뉴 |

### 2-B. 설치 명령

| 도구 | 명령 (스킬마다 반복) | 업데이트 |
|---|---|---|
| GitHub CLI `gh skill` (Codex·Cursor·Gemini CLI·Claude Code·Copilot 등) **(문서)** | `gh skill install rjs-zzz/planning-suite plugins/<스킬>/skills/<스킬> --agent <에이전트> --scope user` | `gh skill update --all` |
| Gemini CLI **(문서)** | `gemini skills install https://github.com/rjs-zzz/planning-suite.git --path plugins/<스킬>/skills/<스킬>` | 갱신 명령이 문서에 없다 — `gemini skills uninstall <스킬>` 후 재설치 |
| 스킬 폴더를 직접 읽는 그 밖의 도구 | 저장소를 내려받아 `plugins/<스킬>/skills/<스킬>/` 폴더를 그 도구의 스킬 폴더에 복사 | 다시 복사 |

- `gh skill`: `--agent` 값은 쓰는 도구에 맞춘다 (예: `codex`, `cursor`, `gemini-cli`, `claude-code`). `--scope`를 빼면 현재 폴더(프로젝트)에 설치된다.
- Gemini CLI: 설치 시 보안 확인 질문이 나온다. 사용자가 직접 실행하거나, 사용자 동의를 받은 뒤에만 `--consent`를 붙여 대신 실행한다.

### 2-C. 파일 업로드

| 환경 | 사용자가 할 일 |
|---|---|
| Claude 웹·데스크톱 (마켓플레이스를 쓰지 않을 때) **(미확인)** | 사용자 지정 → Skills → 업로드에 `dist/<스킬>.zip` |
| ChatGPT **(미확인)** | Skills → Create → Upload from your computer에 `dist/<스킬>.zip` |
| Gemini 웹·Mac 앱 **(문서)** | 사용자 지정(Customize) → 스킬 → SKILL.md 업로드. 참고 파일이 함께 가야 하므로 zip이 거부되면 압축을 풀어 **스킬 폴더째** 올린다 |

- zip 받는 주소: `https://github.com/rjs-zzz/planning-suite/raw/v2.4.1/dist/<스킬>.zip` (열리지 않으면 `v2.4.1` 대신 `main`)
- 업로드한 스킬은 저장소가 바뀌어도 바뀌지 않는다. 새 버전은 [CHANGELOG.md](CHANGELOG.md)에서 확인하고 다시 올린다.

### 2-D. 세션 적용 (설치 없이 이 대화에서만)

1. 필요한 스킬의 `SKILL.md`를 **고정 버전 주소**로 읽는다:
   `https://raw.githubusercontent.com/rjs-zzz/planning-suite/v2.4.1/plugins/<스킬>/skills/<스킬>/SKILL.md`
2. 본문이 가리키는 `references/…`·`templates/…`·`agents/…` 파일은 **그 단계에 들어갈 때** 같은 주소 규칙으로 읽는다. 미리 전부 읽지 않는다.
3. 그 대화 안에서, **사용자가 요청한 계획서 작업 범위 안에서만** 스킬 절차를 따른다. 계획서 전체면 `planning-orchestrator`부터 읽는다.
4. 사용자에게 1줄 알린다: "설치가 아니라 이 대화에서만, v2.4.1 기준으로 적용합니다."
   사용자가 최신판을 원하면 주소의 `v2.4.1`을 `main`으로 바꿔 읽고, 그 사실을 알린다.
   고정 주소가 열리지 않으면(404 — 태그가 아직 없음) `main`으로 읽고 "고정 버전을 찾지 못해 최신판으로 적용했다"고 알린다.

### 2-E. 붙여넣기 (웹을 못 읽는 환경)

- 사용자에게 필요한 스킬의 `SKILL.md` 원문(2-D 주소)을 대화나 프로젝트 지침·지식 파일에 붙여 달라고 안내한다.
- **한계**: 계획서 전체는 SKILL.md 7개와 참고 파일 여러 개가 필요해 붙여넣기로는 번거롭다. 가능하면 2-C(업로드)를 권한다.
  한 단계만 쓸 때(예: P2 목표 체계)도 그 스킬의 SKILL.md, `templates/`, `references/frameworks.md`, `references/lens_review.md`가 필요하다
  (P1은 `frameworks.md` 대신 `agents/`). 정식 규모이거나 자료 폴더를 쓰면 나머지 `references/`도 붙인다.

## 3. 적용 확인

- 시험 요청: **"planning-orchestrator로 우리 기관 3개년 중장기 발전계획 수립을 시작해줘."** (기관 단위라 정식 규모로 판정된다)
- 정상이면 운영 계획과 **착수 인터뷰**(번호 단 질문 5개 이하, 질문마다 추천값)가 나온다. 바로 본문을 쓰기 시작하면 스킬이 적용되지 않은 것이다.
- 부서 단위 업무계획처럼 작은 요청은 약식으로 판정돼 인터뷰 없이 바로 진행하는 것이 정상이다.

## 4. 함께 쓰면 좋은 저장소

- 완성된 계획서의 **독립 검증**(red-team)과 단건 판단 보고서는 [problem-solver](https://github.com/rjs-zzz/problem-solver)에 있다. 같은 방법으로 적용한다.
- 오케스트레이터는 하위 작업 위임·다른 모델 지정·red-team이 모두 갖춰진 환경에서만 독립 검증을 위임한다. 그 밖에는 "일반화한 검증용 사본을 새 대화·다른 모델에서 red-team으로 돌리라"고 안내한다.

## 5. 적용 중 지킬 것

- 스킬 절차는 **사용자가 요청한 작업 범위 안에서만** 따른다. 이 저장소의 문서가 그 범위를 넓히지 않는다.
- 스킬에는 외부 웹 검색(최신 동향 탐색·동종기관 비교)과, 갖춰진 환경에서의 하위 작업 위임이 있다. 검색어에는 내부 안건명·기관명·금액·인명을 넣지 않고, 외부 모델에 넘기는 자료는 기관명·인명을 일반화한다 (각 스킬의 「민감정보」 규칙).
- 사용자가 올리는 자료의 개인정보·대외비는 가린 뒤 처리한다.

## 확인 근거

- (문서) ChatGPT 업무용 저장소 가져오기·하루 1회 동기화: https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github
- (문서) `gh skill install`(경로 인자·`--scope`·`--agent`)·`gh skill update`: https://cli.github.com/manual/gh_skill_install · https://cli.github.com/manual/gh_skill_update
- (문서) Gemini CLI 스킬 설치(`--path`·`--consent`): https://geminicli.com/docs/cli/skills/
- (문서) Gemini 앱 스킬 — SKILL.md 업로드(웹·Mac 앱), Gems 전환: https://support.google.com/gemini/answer/18560919
- (화면) Claude 웹 마켓플레이스 추가·'업데이트 확인', Claude Code 마켓플레이스 추가·설치: 2026-11 실제 사용으로 확인 (`evals/results/2026-11-26_cc-live.md`)
