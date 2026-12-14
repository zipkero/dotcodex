---
name: spec-init
description: "Create or reset a Phased feature spec.md and status README from confirmed requirements."
---

# Spec Init

## 역할과 입력
- 사용자에게 확정받았거나 입력 문서에 확정된 내용으로 적힌 요구사항을 `features/<feature-dir>/spec.md`와 상태 `README.md`로 작성한다.
- 프로젝트 `README.md`, `ROADMAP.md`, 관련 `docs/product.md`, `docs/design.md`와 현재 원본을 필요한 범위에서 확인한다.
- 범위·목표·제약·제외 범위·완료 조건이 결과를 바꿀 정도로 미확정이면 문서를 확정하지 않고 main이 사용자에게 확인한다.

## 생성과 갱신
- 새 디렉터리는 `features/<yyyyMMdd>-<nnn>-<feature-name>/` 형식을 사용한다. 같은 날짜와 이름의 기존 디렉터리는 재사용한다.
- `<feature-name>`은 담당 마일스톤의 ROADMAP 작업 후보 중 이 기능과 같은 것이 있으면 그 이름을 쓴다.
- 담당 마일스톤이 있으면 `ROADMAP M<n>`으로 연결한다. ROADMAP이 없거나 맡는 마일스톤이 없으면 생략한다.
- 기존 문서 갱신은 승인된 범위에서 수행하고, 승인 유지·취소와 상태는 `~/.codex/docs/phased-state.md`를 따른다.
- 요구사항과 제약은 해당 본문에 적고, 출처로 사용한 문서의 경로와 섹션은 입력 맥락에 남긴다.

## README.md 형식
```markdown
# <기능명>

## 개요
<기능의 목적과 배경>

## 상태
- [x] SPEC
- [ ] DESIGN
- [ ] IMPLEMENT

## 문서
- [spec.md](./spec.md)
- [design.md](./design.md) (DESIGN 단계에서 생성)
- [implement.md](./implement.md) (IMPLEMENT 단계에서 생성)

## 이력
- <yyyy-MM-dd>: SPEC 작성
```

## spec.md 형식
```markdown
# <기능명> 명세

## 1. 범위
<작업 경계와 담당 마일스톤이 있으면 `ROADMAP M<n>`>

### 1.1 입력 맥락
<다음 단계의 조사 출발점. 필요 없으면 생략>

## 2. 목표
<왜 필요한지, 사용자에게 어떤 결과를 주는지, 사용자나 문서가 밝힌 품질·규모 수준>

## 3. 제약
<지켜야 할 한계와 사용자가 지정한 검증 방법>

## 4. 제외 범위

## 5. 완료 조건
1. <적용 조건과 기대 결과>
```

## 완료 조건과 상태
- 각 완료 조건에 동작이 시작되는 입력·상태와 관찰할 결과를 적는다. 값의 경계·단위·예외에 따라 판정이 달라지면 그 기준과 출처를 명시한다.
- main은 승인 전에 사용자가 확정한 내용과 기존 명세를 대조한다. 승인 없이 요구가 빠지거나 약해지거나 제외·철회·보류로 옮겨지지 않았는지 확인한다.
- 완료 조건 번호는 `SPEC §5.N` 영구 식별자다. 기존 번호를 재배열·재사용하지 않고 새 조건은 뒤에 추가한다.
- 더 이상 적용하지 않는 조건은 `[철회]` 또는 `[보류]`와 이유를 남긴다. 표시 없는 조건이 적용 중인 완료 조건이다.

## 완료 보고
- 생성·갱신한 파일, 사용한 프로젝트 기준 문서와 승인 상태 변화를 보고한다.
