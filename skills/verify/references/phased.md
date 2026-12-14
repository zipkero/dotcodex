# Phased 검증

## 입력과 판정
- 기능 문서가 모두 존재하고 `SPEC`과 `DESIGN`이 `[x]`여야 한다.
- main이 대상 Task 하나를 확정한다. 검증 주체는 `~/.codex/skills/verify/SKILL.md`의 선택 기준을 따른다.
- 대상 Task의 목적과 검증 조건, 관련 spec의 목표 수준·완료 조건·제약·제외 범위와 `design.md` 결정을 원본에서 확인한다.
- Task를 먼저 판정하고, 이번 승인으로 마지막 매핑 Task가 완료될 때만 매핑된 Task 전체의 변경을 합쳐 `SPEC §5.N` 자체를 판정한다. 개별 Task가 통과해도 시작 조건부터 관찰 결과까지 연결된 동작을 확인할 근거가 필요하다.
- 판정 절차와 출력은 `~/.codex/skills/verify/references/acceptance.md`를 따른다.

## 상태 전환
- main은 거절 시 문제·근거·수정 소유 단계 또는 `Resolution`을 Task의 `최근 reject`에 기록한다.
- 승인 시 기존 `최근 reject`와 재시도 기록을 기능 `README.md` 이력에 보존한 뒤 제거한다.
- `approved`이면 main이 대상 Task만 `[x]`로 바꾸고 적용 기준과 `acceptance.md` §검증 근거의 요약을 `승인 근거`에 직접 기록한다. 원본 로그는 보조 근거로 연결한다.
- Task 승인 후 공통 상태 계약에 따라 `IMPLEMENT`를 갱신하고 이력을 기록한다.
- `rejected`이면 대상 Task를 `[ ]`로 유지한다. 승인된 Task의 재검증이 실패하면 공통 상태 계약에 따라 해당 Task와 영향받는 의존 Task의 승인을 취소하고 `IMPLEMENT`와 이력을 갱신한다.
