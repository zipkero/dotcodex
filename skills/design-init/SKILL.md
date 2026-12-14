---
name: design-init
description: "Draft or revise a Phased feature design.md from approved spec.md."
---

# Design Init

## 역할과 전제
- 승인된 `spec.md`를 구현 Task 작성에 필요한 구조·흐름·인터페이스·영향과 설계 결정으로 구체화한다.
- 기능 `README.md`의 `SPEC`이 `[x]`여야 한다. 충족하지 않으면 `spec-init`으로 반환한다.
- 승인 유지·취소와 상태는 `~/.codex/docs/phased-state.md`를 따른다.

## main 조정
- main은 `analyzer`에게 `design.md` 후보 작성을 맡긴다.
- 호출에는 이번 요청의 목적·변경 범위, feature dir, `README.md`, `spec.md`, 기존 `design.md`·`implement.md`, 적용되는 프로젝트 `AGENTS.md`, 코드 조사 출발점과 이 skill·공통 상태 계약의 절대 경로를 필요한 범위에서 전달한다.
- main은 후보를 원본·승인 범위·작성 기준에 대조해 적용하거나 analyzer에게 수정을 요청한다.
- main은 적용된 전체 설계에서 각 완료 조건의 입력부터 관찰 결과까지 흐름을 따라가며 제약·품질 수준이 유지되는지 확인한다. 하위 영향을 확인하고 상태와 이력을 갱신한다. 부분 적용은 미완료 상태와 남은 작업을 인계한다.

## design.md 형식
```markdown
# <기능명> 설계

## 근거

## 1. 구조

## 2. 데이터 흐름

## 3. 인터페이스

## 4. 영향 범위

## 5. Decision Points
```

## 작성과 완료
- 구현이 지켜야 할 경계·인터페이스·불변 조건과 바꿔도 되는 구현 예시를 구분한다. 선택을 바꿀 때도 유지해야 할 성질을 관련 설계 본문에 적는다.
- 적용 중인 각 `SPEC §5.N`을 관련 설계 본문에서 참조하고, spec과 관련 원본만으로 확인할 수 없는 설계 결정은 `Decision Points`에 둔다.
- 외부 계약·저장 형식·모듈 경계처럼 변경 비용이 큰 결정은 기존 구조 재사용을 포함한 실질적인 대안의 이점·비용과 채택 이유를 `Decision Points`에 적는다.
- spec §1 범위를 넘거나 요구사항·사용자 관찰 결과를 바꾸는 결정은 spec 소유 단계로 반환한다. 승인된 내부 결정은 보존하고 나머지 구현 방법은 Task와 worker의 재량으로 남긴다.
- spec, design과 관련 원본만으로 다음 단계가 Task를 작성할 수 있어야 한다.
- 핵심 결정, 영향 범위와 남은 결정이 있으면 완료 보고에 포함한다.
