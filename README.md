# Codex 전역 설정

이 디렉터리는 Codex의 사용자 정의 운영 지침, agent와 skill을 관리한다. 인증 정보, 세션, 로그와 캐시는 관리하지 않는다.

## 관리 대상

- `AGENTS.md`: 응답과 근거, 주석, 요청 범위, 검증과 외부 호출, 작업 흐름과 역할·승인 경계
- `docs/code-comments.md`: Go·Rust·C# 주석 형식과 Go 동시성, C# null 처리 및 비동기 호출의 취소 기준
- `docs/phased-state.md`: Phased 승인 상태와 의미·의존 관계 기반 무효화
- `agents/*.toml`: analyzer와 verifier 정의
- `skills/*/`: 사용자 정의 skill과 필요한 참조
- `features/**`: Phased 기능 문서
- `.editorconfig`, `.gitattributes`, `.gitignore`: 저장소 관리 설정

## Phased 문서

`features/<feature-dir>/`에는 다음 문서를 둔다.

- `README.md`: 기능 상태와 이력
- `spec.md`: 요구사항·범위·완료 조건
- `design.md`: 구조·설계 결정·영향 범위
- `implement.md`: Task와 검증 조건

별도 `verify.md`는 만들지 않는다.

## 작업 흐름

- 요청 분류·단계 순서·역할과 승인 경계: `~/.codex/AGENTS.md`
- Phased 승인 상태·무효화·이력: `~/.codex/docs/phased-state.md`
- 진행 상태 인수인계: `~/.codex/skills/context-save/SKILL.md`

Phased에서는 main이 확정된 요구와 명세를 대조하고, 설계와 Task의 검증 조건이 입력부터 관찰 결과까지 이어지는지 확인한다. 여러 Task가 하나의 완료 조건을 구현하면 마지막 Task 승인 시 전체 동작을 판정한다.

## 사용자 정의 skill

- `analyze`: 원인·영향·구조·대안을 읽기 전용으로 분석
- `explain`: 전체 흐름 속 대상의 위치와 상세 동작을 다이어그램·근거로 쉽게 설명. 짧은 용어 질문·후속 확인은 제외
- `commit-push`: 이번 작업 변경만 스테이징·커밋하고 요청 시 푸시. 메시지 추천만 요청하면 제목 후보만 제시
- `cross-analyze`: 명시적으로 요청한 질문을 여러 읽기 전용 subagent로 교차검증
- `project-init`: 프로젝트 README·ROADMAP과 필요한 프로젝트 문서 구성
- `spec-init`: 기능 spec과 상태 README 작성
- `design-init`: 승인된 spec 기반 design 작성
- `implement-init`: 승인된 design 기반 Task 작성
- `implement`: Per-Request 직접 구현·위임 또는 Phased Task 구현 조정
- `implement-loop`: 여러 Task의 순차 구현·검증·재시도 조정
- `verify`: 구현의 승인·거절 판정
- `config-review`: 설정의 역할·흐름·중복·충돌·요구사항 왜곡·불필요한 방어 지침·공식 문서 정합성·실행 비용과 README를 읽기 전용으로 감사
- `context-save`: clear·세션 전환 후 재개할 작업 맥락을 `CONTEXT.md`와 참조 원본에 보존
- `context-restore`: 저장 파일·참조 원본·현재 작업 트리로 작업 맥락을 읽기 전용으로 복원

추적 허용 목록 밖의 로컬·Codex 제공·plugin skill은 이 저장소의 관리 대상이 아니다.

## Agent와 참조

- `agents/analyzer.toml`: `design.md`와 `implement.md` 후보를 반환하는 읽기 전용 agent
- `agents/verifier.toml`: 구현의 독립 후보 판정을 반환하는 읽기 전용 agent
- `skills/implement/references/worker.md`: 구현 판단, 회귀 테스트와 검증 결과 인계 기준
- `skills/implement/references/phased.md`: Phased 구현 진입·Task 선택·문서 처리
- `skills/verify/references/acceptance.md`: 구현 승인 판정, 기존 실패 구분과 검증 근거 재사용 기준
- `skills/verify/references/phased.md`: Phased 완료 조건 판정·상태 전환

단계별 절차는 해당 skill, agent 실행 성격은 agent TOML에서 정의한다.

## Git

`.gitignore`는 공유 가능한 관리 파일만 추적하도록 구성한다. `config.toml`, 인증 정보, history, logs, state, cache, sessions, tmp와 `skills/.system/`은 추적하지 않는다.
