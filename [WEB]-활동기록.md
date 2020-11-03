# 활동 기록

## [Day 1] 10/26

### **.success**
- [x] 팀 규칙 작성
- [x] 코딩, 커밋 컨벤션
- [x] 브랜치 관리
- [x] 요구사항 분석 및 정리

### **.fix**
### **.fail**
### .comment

## [Day 2] 10/27
### **.success**
- [x] API 문서 만들기
- [x] REST API에 대해서 배울 수 있었다
- [x] GitHub OAuth 구현
- [x] Local 로그인 구현
- [x] express 세션 적용
### **.fix**
### **.fail**
### .comment


## [Day 3] 10/28
### **.success**
- [x] PR 컨벤션
  - [prefix] {#issueNo} {title}
  - ex) [WEB] #12332 라우팅 구현
- [x] API 명세에 맞게 라우터 작성
- [x] models 일부 작성(assignee 등록 model 테스트 완료)
### **.fix**
- [x] 라우터에 params이 무시되는 오류 해결
```
const router = express.Router({mergeParams: true});
```
### **.fail**
### .comment
- mergeParams 옵션은 처음보는데 기억해야겠다!


## [Day 4] 10/29

### **.success**

- [x] 이슈 생성 기능 구현
- [x] 이슈 조회 개선(keyword 검색 기능 추가)
- [x] 이슈 title 변경 구현
- [x] 이슈 open/close 구현
- [x] 이슈 assignee 변경 개선(bulk 쿼리문으로 변경)
- [x] 이슈의 마일스톤 변경 구현
- [x] PR 충돌 해결 및 Master 브랜치에 머지 후 코드 프리징

### **.fix**

- [x] API 변경
  - 이슈를 등록하는 부분 변경
  - 코멘트 API 전체적 구조 변경

### **.fail**
- 

### .comment

- 월요일부터 3일동안 구조와 문서에 대한 열띤 토론이 있었기에 오늘은 진짜 코드만 작성하면 될 줄 알았다. 하지만 계속해서 변경해야 할 사항이 나온다. 비교적 작은 시스템을 만드는데에도 이렇게 놓친 부분이 많을 줄이야
- prettier에서 printWidth: 100으로 옵션을 수정합시다! (기존 값 : 80)


## [Day 6] 11/02

### **.success**

- API 구현 완성
- API 코드를 서비스로 분리
- 리액트 컴포넌트 나누기

### **.fix**

- getIssues API 수정

### **.fail**

- 

### .comment