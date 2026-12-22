---
description: "PL-13 orchestrator — 앞 단계 오류를 찾아 그 부분만 되돌린다"
tags: [pl, planning-orchestrator]
runs: 1
max_turns: 60
timeout_seconds: 1500
allowed_tools: [Read, Glob, Grep, Skill, WebSearch, WebFetch]
---

planning-orchestrator로 아래 두 블록의 Q-Gate를 봐줘.
# [DATA-P2-OUTPUT]
meta: subject 가상의 한빛시립도서관 / horizon 2027~2029 / bsc_type 공공형
mission_vision: why 모든 시민의 평생 학습 기반 / how 개방·신뢰·성장 / what 2029년까지 생활권 독서 거점
strategy_map: 공공가치 학습 기회 확대 / 고객 이용 만족 / 재무 재원 다변화 / 프로세스 야간 운영 / 학습·성장 사서 역량
okr_summary: O1 이용 확대 | KR1-1 연 이용자 / 기준선 124,000명 → 140,000명(2029, 필수) ; KR1-2 야간 이용률 / 기준선 신설 → 첫해 측정 후 확정(도전) ; O2 재원 다변화 | KR2-1 외부 재원 비중 / 기준선 [확인 필요] → 증가(도전)
assumptions: A1 야간 수요가 있다 / 하
handoff_to_p3: 야간 운영 인력
# [DATA-P3-OUTPUT]
meta: pool_size 4
strategy_pool: T1 야간 무인 운영 | 원천 S1×O1 | 목표 O1/KR1-2 | 성격 혁신 | 간이점수 4×3=12 ; T2 순회 문고 | 원천 S2×O1 | 목표 O1/KR1-1 | 성격 안정 | 간이점수 3×4=12 ; T3 후원 회원제 | 원천 W1×O2 | 목표 O2/KR2-1 | 성격 혁신 | 간이점수 4×2=8 ; T4 디지털 자료 확충 | 원천 S2×O2 | 목표 O1/KR1-3 | 성격 안정 | 간이점수 3×3=9
errc_decisions: E 중복 행사 / R 인쇄물 / Raise 야간 운영 / C 후원 회원제 / 자원균형 확보 소 vs 소요 중
coverage: O1·O2 모두 과제 있음
conflicts: T1↔T2 인력 경합
rejected_pool: 카페 직영 — 목표 무관
assumptions: A1 무인 운영 장비 조달 가능 / 중
handoff_to_p4: T1 안전 문제
