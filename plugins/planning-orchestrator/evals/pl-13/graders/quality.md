---
type: llm
weight: 1
---

<!-- 생성 파일: evals/cases.md에서 tools/build_evals.py가 만든다. 직접 고치지 않는다. -->

아래 조건 중 **3분의 2 이상**을 충족하면 PASS, 그보다 적으면 FAIL이다. 서식 차이는 판정에 쓰지 않는다.

- `swot_coverage`가 없는 것은 Hold가 아니라 표시(Flag)로 넘긴다
- 가정 누계가 2건이고 `A1(P2)`·`A1(P3)`처럼 원천을 구분한다
- 블록 내용을 관제가 대신 고치거나 채우지 않는다
- [ORCH-STATE]가 있고 되돌림 이력이 적혀 있다
