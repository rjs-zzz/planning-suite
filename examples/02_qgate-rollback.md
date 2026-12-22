# 예시 2 — Q-Gate Rollback 판정 (`planning-orchestrator`)

> 형태 예시, 조직·수치는 가상.
> P5 산출물 접수 후 참조 불일치가 발견되어 P2로 되돌리는 관제 턴. 핵심은 **재전파 범위 한정**.

---

## 입력

사용자가 `[DATA-P5-OUTPUT]` 블록을 붙여넣음. 앞선 P2~P4 블록은 상태 원장과 함께 보유. 대조에 쓴 부분만 발췌:

```
P2 okr_summary : KR1-1~1-3, KR2-1~2-2, KR3-1~3-2 (7건)
P3 strategy_pool : 10건 — T4·T7의 목표 참조는 O2
P4 판정 : 통과 6 / 조건부 3(T4·T7·T9) / 보류·기각 1
P5 kpi_map : KPI 9건 — 이 중 T4 KPI → KR2-3, T7 KPI → KR2-4 (둘 다 [신규])
P5 prerequisites_tracks : T4 이행 조건, T9 법무 검토 (T7 이행 조건 없음)
```

---

## 산출물

## 【 기획 오케스트레이션 대시보드 】

### 1. 진행 상황 (State Track)
○ **안건**: 한국○○진흥원 2027~2029 발전계획 / **Cycle**: 1 / **모드**: 통합 / 자동 관통

```
[P1 진단]  ▣ 완료 (Approved 2026-12-15)
[P2 목표]  ▨ 진행 중 (Active — 되돌림 재작업)
[P3 전략]  ▣ 완료 (Approved 2026-12-17) — T4·T7 재검토 대상
[P4 검토]  ▣ 완료 (Approved 2026-12-18) — T4·T7 재검토 대상
[P5 실행]  ▢ 대기 (Locked — 게이트 미통과)
[P6 환류]  ▢ 대기 (Locked)
```

### 2. Q-Gate 검증 보고
○ **검증 대상**: [DATA-P5-OUTPUT] (2026-12-22 접수)
○ **판정**: **Rollback**

| 검증 항목 | 결과 | 비고 |
|---|:---:|---|
| 스키마 (필수 필드) | ○ | 필수 10개 필드 존재 |
| 이월 플래그 (가정·미해결 건) | △ | P4 조건부 3건 중 T7 이행 조건이 `prerequisites_tracks`에 없음 |
| 상호 참조 정합 | ✕ | `kpi_map` 9건 중 2건이 P2에 없는 KR(KR2-3·KR2-4)을 가리킴 |
| 회귀 신호 | ○ | 임계 경로 식별, [신규] KPI 2/9건(과반 아님) |

○ **Rollback 시 — 회귀 지시서**:
- 회귀 목적지: **P2** / 수정 대상: `okr_summary` O2 — T4·T7 성과를 재는 KR의 신설 여부·내용 (P2 재실행에서 결정, 예정 번호 KR2-3·KR2-4)
- 재검토 목록: P3 T4·T7의 목표 참조 → P4 T4·T7의 판정 → P5 `kpi_map` 2행, T7 이행 조건 1건 추가
- 무영향 확정: 미션·비전, O1·O3, 기존 KR 7건, 과제 8건의 참조·판정. P5 로드맵·RACI는 T4·T7 판정이 그대로면 유지
- 사유: T4·T7의 성과를 담을 KR이 P2에 없어 P5가 KR 번호를 새로 만듦. P5만 고치면 목표 연계 근거가 남지 않음

○ 결함 2종(T7 누락 = Hold 수준, KR 참조 불일치 = Rollback) → 무거운 판정 적용
○ 이 게이트의 되돌림 상한(1회) 중 1회 사용 — 고쳐 온 산출물이 다시 Rollback이면 ① 범위 축소 ② 결함 안고 진행 ③ 중단 중 선택
○ 통합 모드: 산출·검증 주체가 같은 모델 — 참조 키·필드 대조이며 독립 검증 아님

### 3. 차기 브리핑 패키지
○ Pass가 아니므로 발급하지 않음 — 위 회귀 지시서로 P2 재실행

### 4. 이월 현황 (Carried Flags)

| 구분 | 건수 | 내역 요약 |
|---|:---:|---|
| 가정 누계 (P1~) | 7건 | P1 2 / P2 3 / P4 2 (P5 가정 2건은 게이트 통과 후 합산) |
| 법률 미해결 | 1건 | T9 — 법무 검토 병행 트랙 |
| 상충·조정 대기 | 0건 | |
| 총량 잔여 초과·보류 | 1건 | P4 총량 '보류' — 재무 자료 확보 필요 |

---

# [ORCH-STATE] (상태 원장)

```markdown
# [ORCH-STATE]
## meta
- subject: 한국○○진흥원 2027~2029 발전계획 / cycle: 1 / updated: 2026-12-22
- mode: 통합 · 자동 관통 / entry: P1 / scale: 정식

## phases
- P1: Approved(2026-12-15) | P2: Active | P3: Approved(2026-12-17)
- P4: Approved(2026-12-18) | P5: Locked | P6: Locked
- skipped: 없음

## carried_flags
- assumptions: [A1(P1)·A2(P1)·A1(P2)·A2(P2)·A3(P2)·A1(P4)·A2(P4), 누계 7건]
- legal_open: T9 법무 검토 (1건)
- conflicts_open: 없음
- resource_open: P4 총량 '보류' — 재무 자료 없음
- inputs_missing: A·B·C·D·E·F·G
- sources: 자료 없음
- waiting: 없음
- intent: I1 내부 공유(추천) / I2 보완(추천) / I4 중간(추천)
- assembly: 대기
- independent_review: ①레드팀 미실시(조립 전) ②타사 모델 미실시(미수행 추천)
- delegation: 통합 · 병렬 없음
- scan_log: 없음

## gate_log
- 2026-12-15 P1 게이트: Pass / 2026-12-16 P2 게이트: Pass / 2026-12-17 P3 게이트: Pass / 2026-12-18 P4 게이트: Pass / 2026-12-22 P5 게이트: Rollback

## rollback_log
- 2026-12-22 P5→P2 회귀: kpi_map 2건이 P2에 없는 KR 참조 | P2 O2 KR → P3·P4 T4·T7 → P5 kpi_map 2행·T7 이행 조건 | 진행 중

## next_action
- 회귀 보고 후 P2를 지정 범위로 재실행 → [DATA-P2-OUTPUT] 재접수, 재검토 목록만 Q-Gate
```
