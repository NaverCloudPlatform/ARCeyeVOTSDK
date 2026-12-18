# ChangeLog

## [0.11.0] - 2026-12-17

### Features

- Android 16KB 페이지 정렬 지원
- 포즈 필터 크기를 런타임에 변경하고 조회하는 `SetPoseFilterCapacity`, `GetPoseFilterCapacity` 추가

### Changes

- Unity 최소 지원 버전을 6000.0으로 변경

### Bug Fixes

- Android x86_64 폴더에 ARM64 바이너리가 들어 있던 문제 수정
- 요청의 timestamp가 해제된 문자열을 가리키던 문제 수정
- Windows x64에서 요청 timestamp가 32비트로 잘리던 문제 수정
- `VOTRequestEventData.Timestamp`가 항상 0이던 문제 수정

## [0.10.0] - 2025-11-10

### Features

- 샘플 프로젝트 구조 변경
- 샘플 프로젝트 내의 불필요 의존성 제거

### Bug Fixes

- 응답 수신 간에 크래시가 발생하는 문제 수정

## [0.9.0] - 2025-03-13

- VOTSDK 패키지 배포
