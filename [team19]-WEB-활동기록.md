# 활동 기록

## [Day 1] 10/26

- [x] 팀 규칙 작성
- [x] 코딩, 커밋 컨벤션
- [x] 브랜치 관리
- [x] 요구사항 분석 및 정리

## [Day 2] 10/27

- [x] API 문서 만들기
- [x] REST API에 대해서 배울 수 있었다
- [x] GitHub OAuth 구현
- [x] Local 로그인 구현
- [x] express 세션 적용

## [Day 3] 10/28

- [x] PR 컨벤션
  - [prefix] {#issueNo} {title}
  - ex) [WEB] #12332 라우팅 구현
- [x] API 명세에 맞게 라우터 작성
- [x] models 일부 작성(assignee 등록 model 테스트 완료)
- [x] 라우터에 params이 무시되는 오류 해결

```
const router = express.Router({mergeParams: true});
```
