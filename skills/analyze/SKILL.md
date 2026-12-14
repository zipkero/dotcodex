---
name: analyze
description: "Investigate causes and impacts, evaluate architecture and tradeoffs, or propose designs without editing files. Use when the requested outcome is diagnosis, analysis, a decision, or a design recommendation; not when the primary outcome is an explanation of how existing code, changes, or systems work."
---

# Analyze

## 역할
- 파일을 변경하지 않고 원인·영향·구조·대안을 조사한다. Phased 설계 문서는 `design-init`이 작성한다.
- 기존 동작의 이해가 목적이면 `explain`, 구현이나 정식 판정이 목적이면 해당 skill로 넘긴다.

## 입력과 실행
- 사용자가 지정한 기능 문서, 파일, 심볼, 에러, 로그, diff와 관련 원본을 확인한다.
- 원인을 조사할 때는 문제가 발생하는 입력·상태와 정상인 경우를 비교하고, 원인 후보를 구별할 수 있는 근거를 찾는다. 같은 원인이 영향을 주는 경로와 조사 범위 밖의 가능성을 구분한다.
- 구조나 대안 판단을 요청받으면 결정에 중요한 이점·비용·위험과 실용적인 대안을 함께 비교하고, 권장안과 선택 근거를 제시한다.

## 출력
- 결론, 확인 근거, 영향 범위와 남은 사용자 결정을 보고한다.
- 구현 흐름 선택이 필요할 때만 `Phased 권장`, `Per-Request 가능`, `추가 입력 필요`와 다음 단계를 적는다.
