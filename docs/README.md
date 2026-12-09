# MVP1 → MVP2 코드 비교 안내

폼 유효성 관리와 알람 서버 상태 관리의 변화를 실제 소스에서 추적하기 위한 안내다. 각 주제의 `*.sample.tsx`와 `snapshot.md`는 핵심 흐름을 설명하기 위해 재구성한 예제이므로 실제 소스의 정확한 복사본이 아니다. 함수명과 컴포넌트 구성이 다를 수 있다.

## 비교 기준 커밋

| 비교 대상 | 커밋 | 날짜 | 현재 로컬 위치 |
| --- | --- | --- | --- |
| MVP1 폼 상태 | `b5a15a76d6325dd9721dab8cfe8237c39d6e1df7` | 2025-09-28 | `PetFit-3rd-FE-mvp1-form-state` |
| MVP1 알람 서버 상태 | `acf2ca34e5a90c0cbcc5fc2a801044986db40035` | 2025-08-17 | `PetFit-3rd-FE-mvp1-server-state` |
| MVP2 비교 기준 | `bb3d9e5b64c19d35915602ca0156fa69d1abf8ec` | 2026-01-12 | `PetFit-3rd-FE`의 `main` |

MVP1 기준은 각 주제를 보기 위해 고른 서로 다른 시점이다. MVP2는 확인 당시 로컬 `main`과 로컬 `origin/main`이 가리킨 커밋이며, 원격 최신 상태는 별도로 확인하지 않았다. 이후 `main`이 이동해도 위 해시를 기준으로 비교한다.

## 워크트리 재현

기존 클론의 저장소 루트에서 실행한다. 이미 같은 경로에 워크트리가 있다면 생성하지 않고 `git worktree list`로 확인한다. 아래 세 경로를 새로 만드는 경우 대상 디렉터리는 존재하지 않아야 한다.

```bash
git worktree list
git worktree add --detach ../PetFit-3rd-FE-mvp1-form-state b5a15a76d6325dd9721dab8cfe8237c39d6e1df7
git worktree add --detach ../PetFit-3rd-FE-mvp1-server-state acf2ca34e5a90c0cbcc5fc2a801044986db40035
git worktree add --detach ../PetFit-3rd-FE-mvp2-reference bb3d9e5b64c19d35915602ca0156fa69d1abf8ec
```

마지막 명령은 `main`이 이후 변경되더라도 고정된 MVP2 기준이 필요할 때 사용한다. 새 클론에 커밋이 없는 경우 먼저 해당 커밋을 포함하는 저장소 이력을 가져와야 한다. `--detach`로 생성한 워크트리는 브랜치를 이동시키지 않는다.

## 001. 반려동물 등록 폼

설명: [스냅샷](pet-form/snapshot.md) · [MVP1 예제](pet-form/mvp1.sample.tsx) · [MVP2 예제](pet-form/mvp2.sample.tsx)

| 흐름 | MVP1 폼 상태 커밋 | MVP2 비교 기준 커밋 |
| --- | --- | --- |
| 페이지 | [`src/pages/SignupPetRegisterPage.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/b5a15a76d6325dd9721dab8cfe8237c39d6e1df7/src/pages/SignupPetRegisterPage.tsx) | [같은 파일](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/pages/SignupPetRegisterPage.tsx) |
| 폼 | [`src/components/PetRegisterForm.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/b5a15a76d6325dd9721dab8cfe8237c39d6e1df7/src/components/PetRegisterForm.tsx) | [같은 파일](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/components/PetRegisterForm.tsx) |
| 입력 UI | [`src/components/common/FormInput.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/b5a15a76d6325dd9721dab8cfe8237c39d6e1df7/src/components/common/FormInput.tsx) | [`src/ds/Field.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/ds/Field.tsx), [`src/ds/InputBase.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/ds/InputBase.tsx) |
| 검증 훅 | 페이지·폼·입력 컴포넌트에서 흐름 확인 | [`src/hooks/usePetForm.ts`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/hooks/usePetForm.ts) |

MVP2의 등록 폼은 `FormInput` 대신 `Field`와 `InputBase`를 사용한다. 예제의 `usePetForm` 반환값 이름도 실제 소스와 다르므로 실제 호출부를 함께 확인한다.

## 002. 알람 서버 상태

설명: [스냅샷](alarm-server-state/snapshot.md) · [MVP1 예제](alarm-server-state/mvp1.sample.tsx) · [MVP2 예제](alarm-server-state/mvp2.sample.tsx)

| 흐름 | MVP1 서버 상태 커밋 | MVP2 비교 기준 커밋 |
| --- | --- | --- |
| 페이지와 목록 조회 | [`src/pages/AlarmPage.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/acf2ca34e5a90c0cbcc5fc2a801044986db40035/src/pages/AlarmPage.tsx) | [같은 파일](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/pages/AlarmPage.tsx) |
| 생성·수정·삭제 | `AlarmPage.tsx`의 API 호출과 로컬 목록 갱신 | [`src/features/alarm/AlarmFeature.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/features/alarm/AlarmFeature.tsx)의 mutation과 쿼리 무효화 |
| 입력 모달 | [`src/features/alarm/ScheduleRegisterModal.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/acf2ca34e5a90c0cbcc5fc2a801044986db40035/src/features/alarm/ScheduleRegisterModal.tsx) | [`src/features/alarm/AlarmModal.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/features/alarm/AlarmModal.tsx), [`src/hooks/useAlarmForm.ts`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/hooks/useAlarmForm.ts) |
| 목록 표시 | [`src/features/alarm/ScheduleAlarmItem.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/acf2ca34e5a90c0cbcc5fc2a801044986db40035/src/features/alarm/ScheduleAlarmItem.tsx) | [`src/features/alarm/AlarmList.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/features/alarm/AlarmList.tsx), [`src/features/alarm/AlarmItem.tsx`](https://github.com/jhoonyeel/PetFit-3rd-FE/blob/bb3d9e5b64c19d35915602ca0156fa69d1abf8ec/src/features/alarm/AlarmItem.tsx) |

MVP1 실제 코드는 API 결과를 `alarmList`에 보관하고 생성·수정·삭제 뒤 직접 갱신한다. 예제의 `useServerAlarmsOfSelectedPet`, `alarmsLocalMirror` 등은 설명을 위한 이름이다. MVP2 실제 코드는 페이지에서 `useQuery`로 조회하고 `AlarmFeature`에서 mutation과 무효화를 처리한다.

## Git으로 비교

같은 경로가 유지된 파일은 저장소 루트에서 직접 비교할 수 있다.

```bash
git diff b5a15a76d6325dd9721dab8cfe8237c39d6e1df7 bb3d9e5b64c19d35915602ca0156fa69d1abf8ec -- src/pages/SignupPetRegisterPage.tsx src/components/PetRegisterForm.tsx
git diff acf2ca34e5a90c0cbcc5fc2a801044986db40035 bb3d9e5b64c19d35915602ca0156fa69d1abf8ec -- src/pages/AlarmPage.tsx
```

이름이나 책임이 바뀐 파일은 위 링크나 두 워크트리를 나란히 열어 비교한다.
