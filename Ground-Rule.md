### 회의
- 아침 스크럼 시간에 회의하기 
  - 시간: 10시 ~ 10시반
- 필요할 때마다 수시로 모일 수 있게 온라인 상태 유지하기 (10시 ~ 18시)

### 디렉토리
- Android / BE 구분해서 사용

### 브랜치 전략
```
- dev-AOS
  - feature-이슈번호: 기능 구현 브랜치
- dev-BE
  - feature-이슈번호: 기능 구현 브랜치
```
- Merge 할 때 pull requests 사용해서 merge 하기


- feature 브랜치 네이밍
```
[BE|AOS]-<feature>-<이슈번호>
예시: BE-feature-#21
```

### 커밋 컨벤션
|커밋 타입|설명|
|--|--|
|Feat|	새로운 기능 추가|
|Fix|	버그 수정|
|Docs|	문서 작업 수정|
|Refactor|	코드 리팩토링|
|Style|	코드 컨벤션 수정 (함수/변수명 변경 포함)|
|Test|	테스트 코드 작성|
|Chore|	소스 코드를 건들지 않는 작업 (빌드 업무 수정)|
|Design|	디자인 (스토리 보드) 작업|
|Build|	빌드 관련 작업|

커밋 메시지 예시
```
Feat: 조회 기능 추가

- 설명
- 설명
```

### Github 저장소 관리
- Projects
FE, AOS 별 1개 씩 Project 생성 및 관리


