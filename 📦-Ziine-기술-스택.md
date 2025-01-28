## 아키텍처 패턴

- 클린 아키텍처
- 3tier
  - 프로젝트 규모가 크지 않음으로 분리를 지양함(최소한의 분리 의도)
  - data/domain/presentation 각각의 레이어의 경우 모듈을 통한 분리
  - 안드로이드 특성상 core 빌드 모듈은 따로 분리
  - 네비게이션의 경우 패키징으로 명시적 분리

- Presentation layer 아키텍처 패턴
  - MVVM을 사용하되 MVI 패턴에서 보편적으로 사용되는 일부 관점 차용
  - 기본적으로 MVVM 패턴을 사용
  - UDF 패턴을 이용
  - 불변모델을 이용

## UI 스펙

- Compose 

## DI

- Hilt
  - Koin 사용시 compose navigation 구현 방식이 번잡해지는 상황을 배제

## 서버통신

- retrofit2

## Json converting

- Kotlinx.serialization

## testing

- kotest

