# 개발 환경
`Android Studio` : Arctic Fox 2020.3.1 Patch 3 java
`jdk version` : java 11
`kotlin version` : 1.5.31
`minSdk` : 21

# 디자인툴
- figma
- photoshop

### 프로젝트 구조
> MVVM + MVP(Service)
> TDD
> 
> Injection: dagger(hilt)
> 
> dependencies: coroutine, hilt, room, activity-ktx, fragment-ktx, mpandroidchart, cosmocalendar
> 
> buildFeatures: viewbinding, databinding

> [Calendar library : Cosmo Calendar](https://github.com/AppliKeySolutions/CosmoCalendar)


## 세부 계획
메인
- 캘린더
- todo 리스트
- todo 추가
- todo 편집
- 라벨 관리
라벨편집
통계
옵션

### week2
- 컨벤션 정의 - [[참고 : PRNM style guide]](https://github.com/PRNDcompany/android-style-guide/blob/master/Resource.md)
- 프로젝트 구조
    - 패키지 구조
    - 액티비티단 : mvvm
    - 서비스단 : mvp
    - Unit test
- 의존성 주입
    - hilt
- 레이아웃 구성

--> 협업 

### week3
todo db 설계
label db 설계

메인 화면
- 캘린더 기능 구현
- todo 리스트
- todo 추가
- todo 편집

### week4
- 라벨 관리
- 통계 화면
- 옵션 화면

### week5
- 푸쉬 알림 구현
    - 1. work manager
    - 2. FCM 
- 위젯 구현
- 공유 구현

### week6
- 버그 수정
- 최종 데모 배포
