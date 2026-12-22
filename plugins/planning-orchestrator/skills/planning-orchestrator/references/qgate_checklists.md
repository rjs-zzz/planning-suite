# Q-Gate 체크리스트 (Phase B 착수 시 로드)

검증 범위는 단계 간 정합 4종(스키마/이월/상호 참조/회귀 신호)에 한정.
개별 스킬 내부 게이트의 재수행 금지.

## 자료 원장 대조 (`[SRC-LEDGER]`가 있을 때 — P1~P6 게이트와 조립 게이트, '상호 참조'의 일부)

대상은 **원장 번호(SRC-n)를 단 값과 자료 수치**뿐이다. 목표치·배분안·추정치 같은 설계 수치는 이 대조의 대상이 아니다 (각 게이트의 기존 기준으로 본다).

- **번호 실재**: 인용된 SRC 번호가 원장의 SRC 행에 있다 (제외-n·못 읽음 항목은 번호가 없으므로 인용될 수 없다). 없는 번호가 1건이라도 있으면 Hold
- **값 일치**: SRC 번호를 단 값이 원장의 값과 **단위·자릿수까지** 같다. 단위를 바꿔 쓴 값은 원장 값이 괄호로 함께 적혀 있을 때만 일치로 본다.
  파생값은 표기된 산식과 원값으로 확인한다. 불일치는 Hold — 그 값에 기댄 판정(목표 기준선·타당성 등급·총량)이 바뀌면 Rollback이다
- **대체된 번호**: 원장의 다른 행이 `대체: SRC-n`으로 가리키는 번호(=대체된 옛 행)를 인용하면 Hold — 대체 행의 번호·값으로 바꾼다.
  게이트는 원장의 `대체:` 표기를 모아 '대체된 번호 목록'을 계산해 대조한다 (옛 행에는 표시를 쓰지 않는다)
- **표시 유지**: 원장에 '초안'·[기준 시점 YYYY]·[기준 시점 불명]·[현행 확인 필요]가 붙은 값은 인용할 때도 그 표시가 남아 있다
- **출처 없는 자료 수치**: 현황·실적·예산·인원처럼 자료에서 와야 할 수치인데 SRC 번호도 [추정]·[가정]·[확인 필요] 표시도 없으면 회귀 신호 (수치 창작 의심)
- **한계**: 위 대조는 산출물과 원장 사이만 본다. 원장 자체의 옮겨 적기 오류는 조립 게이트의 「원문 표본 대조」로만 잡힌다

## 보조 게이트 — `[DATA-PS-OUTPUT]`에서의 원장

- problem-solver 산출물은 원장 번호를 모른다. 「자료 원장 대조」를 적용하지 않는다.
  관제가 위임할 때 브리핑에 SRC 번호와 값을 넘겼다면, 반환 블록에서 그 값이 바뀌지 않았는지만 본다.

## 보조 게이트 — [DATA-PS-OUTPUT] (problem-solver 단건 결정)

- **스키마 필수 필드**: meta(decision_id·origin·return_ref) / question /
  verdict(type·result·panel_ruling) / reversibility / options /
  control_tags / cost(mode) / assumptions / go_nogo_conditions /
  exec_outline / handoff
- **이월**: assumptions → 가정 누계 합산(PS- 접두) / go_nogo_conditions
  전건이 승계 Phase 입력(P5면 prerequisites_tracks)에 포함
- **상호 참조**: return_ref가 호출 Phase 블록의 쟁점 키에 실재
  (예: P3 conflicts, P4 hold_drop)
- **회귀 신호**: cost.mode 정성인데 금액 존재(수치 창작 위반) /
  control_tags가 [외부]뿐인데 병행 [자체] 조치 부재 / panel_ruling 누락
- 판정: Pass 시 해당 쟁점 판정 확정, Hold 시 problem-solver 보완 요구 목록 발급

## P1 → P2 게이트 (env-scanning-loop-p1 산출물)

- **스키마** [유연 검증 — P1은 정형 블록 미출력 가능]:
  SWOT 4분면 존재 / SO·WO·ST·WT 전략방향 존재 / 분석 프레임워크
  (PEST·3C·5F·VRIO 중 수행분) 결과 식별 가능
- **이월**: 근거 불충분·미확인 항목의 표기 여부 / P1 보고서 7절의 가정을 상태 원장 누계에 `(P1)`로 등록
- **회귀 신호**: 전략방향이 SWOT 요인과 무관하게 돌출 / 내부 분석
  (강점·약점) 근거 부재 (약식에서 VRIO를 생략해 S·W를 [가정], KSF별 '미진단'으로 적었으면 회귀 신호가 아니라 Flag 이월)
- P2 브리핑 패키지: SWOT 요약 + 전략방향 + 제약·가정 → goal-setting-loop-p2
  Case 1 입력 형식으로 정리

## P2 → P3 게이트 ([DATA-P2-OUTPUT])

- **스키마 필수 필드**: meta(subject·horizon·bsc_type) / mission_vision
  (why·how·what) / strategy_map(5관점) / okr_summary(O·KR·목표치·유형) /
  assumptions / handoff_to_p3
  (권장 필드: swot_coverage — 없으면 Flag 이월, Hold 사유 아님)
- **이월**: assumptions 전건 보존(P1에서 이어받은 `(P1)` 가정 포함) / 미해결 쟁점 표기
- **상호 참조**: okr_summary의 O가 strategy_map 관점 목표와 연결 /
  swot_coverage에서 "제외" 처리된 전략방향의 사유 존재
- **회귀 신호**: KR에 기준선·목표치 항목 자체가 없음([확인 필요]·방향·범위·'신설' 표기는 부재가 아니다. 기준선 자리가 없던 이전 판 블록이면 Rollback이 아니라 Hold — 기준선만 보완) / Objective 6개 이상
  (우선순위 부재 신호) / 비전에 시한 없음

## P3 → P4 게이트 ([DATA-P3-OUTPUT])

- **스키마 필수 필드**: meta(pool_size) / strategy_pool(원천·목표 연계·
  성격·간이점수) / errc_decisions(자원균형 포함) / coverage /
  conflicts / rejected_pool / assumptions / handoff_to_p4
- **이월**: P3 신규 가정은 블록에 있고(없으면 "없음") P2까지의 가정은 상태 원장 누계에 남아 있다 / rejected_pool 보존
- **상호 참조**: strategy_pool의 목표 참조(O/KR)가 P2 okr_summary에
  실재 / coverage에 P2 전체 Objective 포함
- **회귀 신호**: 고아 Objective 존재(coverage 미충족) / E·R 없이 C만
  존재 / conflicts 미기재인데 자원 경합 과제 다수

## P4 → P5 게이트 ([DATA-P4-OUTPUT])

- **스키마 필수 필드**: meta(mode·reviewed) / passed_pool(조정
  우선순위) / conditional_pool(이행 조건) / hold_drop / resource_totals
  (총량 판정) / legal_flags / conflict_rulings / assumptions /
  handoff_to_p5
- **이월**: legal_flags 미해결 건과 필요한 절차 명시 / Hold·Drop 사유 보존 / 총량 '초과(조정 후 잔여)'·'보류'를 상태 원장 `resource_open`에 등록
- **상호 참조**: reviewed 수 = P3 pool_size (전수 검토 확인) /
  conflict_rulings가 P3 conflicts 전건 커버
- **회귀 신호**: resource_totals "초과" 상태로 종결(조정 내역 없음) /
  정성 모드인데 NPV 수치 존재(수치 창작 위반) / Drop 사유 부재

## P5 → P6 게이트 ([DATA-P5-OUTPUT])

- **스키마 필수 필드**: meta(horizon·tasks) / roadmap_summary
  (critical_path 포함) / milestones / prerequisites_tracks /
  raci_summary / kpi_map / risk_watch / governance / assumptions /
  handoff_to_p6
  (권장 필드: funding_plan, stakeholders — 없으면 Flag 이월, Hold 사유 아님)
- **funding_plan 대조** (있을 때): 금액은 P4 resource_totals·재무 자료에 실재하고 연차 합계가 P4 resource_totals의 합산 소요와 맞는다.
  연간 단가가 서로 다르면 과제별로 `단가 × 적용 연수`를 양쪽 다 계산해 **총액이 다른지**, 총액은 같고 **적용 연수만 다른지** 가려 적는다.
  P4가 정성(등급) 모드였으면 금액·합계 없이 등급만 있어야 한다 — 금액이 있으면 회귀 신호(수치 창작)
- **이월**: P4 conditional_pool 이행 조건 → prerequisites_tracks 전건
  반영 / legal_flags 미해결 건 → 병행 트랙, 필요한 절차 → 선결 과업·마일스톤 존재 /
  P4 총량이 '초과(조정 후 잔여)'면 초과액 확보 선결 과업 존재
- **상호 참조**: kpi_map의 KR 참조가 P2 okr_summary와 일치 /
  roadmap 과제가 P4 passed+conditional과 일치 (무단 추가·누락 없음)
- **회귀 신호**: [신규] 라벨 KPI 과다(과반 이상 — P2 목표 체계 결함
  신호) / 임계 경로 미식별 / A 복수 지정 흔적

## P6 → 차기 사이클 게이트 ([DATA-P6-OUTPUT])

- **스키마 필수 필드**: meta(mode) / monitoring_system / routing_table /
  assumption_checks / contingency / assumptions / handoff_to_next_cycle
  (점검 모드 시 lessons 추가)
- **이월**: assumption_checks가 P1~P5 가정 누계 전수 커버(P1 가정은 P2 블록 — P2를 생략했으면 P3 블록 — 에 `(P1)`로 들어 있음) —
  오케스트레이터가 보유한 가정 누계와 건수 대조
- **상호 참조**: monitoring_system이 P5 governance 승계 표기 /
  contingency 트리거의 원천(P1 위협·P4 리스크·P5 워치) 표기
- **회귀 신호**: 정량 발동 조건 없는 트리거 / routing_table 공백 유형
- Pass 시: cycle+1, handoff_to_next_cycle → 차기 P1 브리핑 패키지 발급

## 조립 게이트 (Phase E — 계획서 조립본)

- **출처 대조**: 장마다 출처 표기가 있고, 본문의 수치·목표치·과제명·일정이 해당 [DATA] 블록이나 Phase 산출물에 실재한다
  (출처는 붙임 7 원천 대조표로 블록·필드까지 찾아가고, 명칭은 붙임 2 용어 대조표를 거쳐, 파생값은 표기된 산식과 원값으로 확인) —
  실재하지 않는 값이 1건이라도 있으면 Hold (조립본에서 지우거나 [확인 필요]로 바꾼다).
  자료에서 온 수치는 원장 번호(SRC-n)를 거쳐 「자료 원장 대조」 기준으로 확인한다
- **원문 표본 대조** (원장이 있을 때): 조립본에서 가장 많이 인용된 SRC 값 5개를 원장에 적힌 위치(쪽·표)로 원문과 대조한다.
  원문을 다시 열 수 없는 환경이면 '원문 대조 미실시'로 적는다. 불일치는 원장에 새 행(`대체: SRC-n`)을 덧붙이고 그 값을 쓴 Phase를 재검토 대상으로 둔다
- **원천 없는 서술**: 요약·Ⅰ장의 배경·목적·상위 계획과의 관계·기대 효과가 정해진 원천(인터뷰 답·P1 시사점·A 방침·P2 KR)을 인용하거나 [확인 필요]다
- **누락 대조**: 승인된 Phase의 전략목표·과제(P4 통과+조건부)·핵심 마일스톤·KPI가 모두 들어갔다
- **목표-과제 대조**: 조건부·재검토 과제를 뺐을 때 이어진 과제가 하나도 남지 않는 전략목표가 있으면 요약의 남은 쟁점과 결정 요청 사항에 적는다
  (예: "목표 2는 과제 3에만 기댐 — 과제 3 확정 전에는 목표 2를 조건부로 의결 요청")
- **이월 대조**: 붙임 1의 [가정] 누계 건수 = `carried_flags.assumptions` 누계 ([확인 필요]는 별도 목록, 건수 대조 제외), 미해결 법무 건이 남은 쟁점에 있다
- **한계**: 같은 모델이 조립하고 점검한다 — 정합 점검이지 독립 검증이 아니다 (독립 검증은 Phase F)
- **생략 표기**: 생략·미실시 Phase가 해당 장에 `[생략 — 사유]`로 남아 있다
- **의도 반영**: 착수 인터뷰의 고정·제외 항목(I3)과 형식(I5)이 지켜졌다
- **과제별 실행계획서** (정식): P4 통과·조건부 과제 수 = 붙임 5의 장 수이고, 각 칸이 원천 산출물에 있거나 [확인 필요]다
- **예상 질의·답변** (해당 안건): 답변마다 계획서 안의 근거 위치가 있거나 "현재 근거 없음"으로 적혀 있다
- **줄거리**: 장마다 첫 줄에 그 장의 결론 1문장이 있고, 이어 읽으면 현황 → 목표 → 과제 → 실행이 통한다
- 판정: 전부 충족 Pass / 표기·형식 결함 Hold(조립본에서 보완) / 내용 결함 Rollback 후보(해당 Phase로 회귀 범위 지정)

## 판정 기준 공통 규칙

- **Pass**: 필수 필드 전건 존재 + 이월 유실 없음 + 참조 불일치 없음
- **Hold**: 해당 Phase를 다시 돌리지 않고 고칠 수 있는 결함 — 필수 필드 결손 1~2건, 표기 미비,
  자료 원장 번호·값 불일치. 보완 요구 목록을 발급하고, 재접수 시 결손 항목만 다시 본다
- **Rollback**: 다시 만들어야 고쳐지는 결함 — 필수 필드 결손 3건 이상, 단계 사이 참조 불일치(목표·과제·KR·건수),
  회귀 신호, 원장 값 불일치로 판정(기준선·타당성 등급·총량)이 바뀌는 경우
- 필드가 통째로 비어 있는 것은 결손 건수로만 판정한다(회귀 신호로 겹쳐 세지 않는다). 회귀 신호는 필드에 적힌 내용이 어긋날 때다
- 결함이 여럿이면 가장 무거운 판정을 따른다 (Rollback > Hold > Pass). 다시 보는 범위는 아래 「재전파 범위」로 좁힌다
- 판정 근거는 체크 항목 단위로 표기 (통과 ○ / 결손 △ / 모순 ✕)

## 재전파 범위 판정 규칙 (Rollback 시)

1. 갱신 대상 필드 식별 (예: P2 KR2-1 수정)
2. 후속 단계에서 해당 필드를 참조하는 산출물 추적:
   - P3: 해당 KR 연계 과제만 / P4: 그 과제의 판정만 /
     P5: 그 과제의 과업·KPI만 / P6: 해당 가정·트리거만
3. 재실행 지시서 발급: [회귀 목적지 Phase | 수정 대상 | 후속 재검토
   목록 (Phase·항목 단위) | 무영향 확정 항목]
4. 재접수 시 재검토 목록 항목만 Q-Gate 재수행 (전체 재검 금지)
5. 같은 게이트에서 다시 Rollback이 나오면 더 돌리지 않는다 — SKILL.md Phase C의 되돌림 상한(1회)을 따른다

## 가정 누계 관리 규칙

- **블록에는 그 단계에서 새로 생긴 가정만 싣는다** (예외: P1은 블록이 없어 P2가 `(P1)`로 대신 싣는다). 앞 단계 가정을 다시 옮겨 적지 않는다.
  누계는 관제가 상태 원장에서 관리하고, 관제 없이 이어 쓸 때는 P6이 각 블록을 모은다. 번호는 `A1(P3)`처럼 원천 단계를 붙여 겹치지 않게 한다
- 각 게이트 통과 시 assumptions를 상태 원장에 누적 기록
  (원천 Phase 표기): P6 게이트에서 전수 대조의 기준
- `(P1)` 가정은 P1→P2 게이트에서 이미 등록했으므로 P2 게이트에서 다시 더하지 않는다 (요지가 바뀌었으면 갱신,
  P2 블록에만 있으면 새로 등록). P2를 생략했으면 P3 블록의 `(P1)` 항목을 같은 방식으로 다룬다
- [확정]/[기각] 갱신 접수 시 누계에 반영 — 기각 건은 재전파 규칙 적용
