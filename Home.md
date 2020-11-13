# 피어세션

## 12조
- 박성민
- 이승진
## 19조
- 남기범
- 조기현

## 고민거리
### 사진 처리
- 서버에 이미지 업로드 후 이미지 링크 등록
### 다크모드
- 색상 지정
### 웹과 협업하며 느낀점
- API 문서 갱신하는 데 다 같이 참석해야 했음.
- 여러 api 에서 변수명에 차이가 있어 문제가 생기는 경우가 있었음
- 모델을 재사용할 수 있으면 더 좋을 것 같음
- 처음 프로젝트를 기획할 때, 서로 좀 더 상의를 많이 해야할 것 같다는 생각이 들었음
### 탭바 처리
- 스토리보드에서 설정
- https://stackoverflow.com/questions/24353265/hide-tabbar-and-show-navigationcontroller-toolbar-on-button-click
- Mark as checked "Hide Bottom Bar on Push" for the Custom View Controller
- Mark as checked "Show Toolbar" for the Navigation Controller
- viewDidAppear() 때와 옵션에 따라 Tabbar Controller 를 Hidden 처리해주었음
- 디테일뷰에서 하단 바 처리를 아직 하지 못했음 -> HOW?

### Comment Cell 마크다운
- 내용에 따른 높이를 계산해서 높이 변경
- 텍스트에 Attribute 적용하여 view 반영

## Apple Login
- username 처리
    - 따로 가입 페이지를 만들어둠

## github 병합 문제
- .DS_Store가 master에는 존재하지 않는데, 다른 브랜치에 올라가 있어서 삭제해줌

## 후기
- 좋은분들과 함께해서 즐거웠습니다!
- 조금 아쉽지만 그래도 만족스러운 프로젝트였습니다.
- 야근에 주말출근까지해서 너무 힘들었지만, 결과물이 만족스러워서 다행입니다!
- 음... 마지막까지 포기하지 않고 구현 가능한 디테일에 신경쓴 나에게 박수를 보내고 싶네요 ㅎㅎ.

# 🔊 11.13(금) 지정 3주-(Week3) 피어세션(WEB)

## 참여자

### 12팀
> J013 구승효
> J184 박재윤
> J186 정수원

### 19팀
> J020 권현준
> J035 김민성
> J106 신지연


### QnA
- API 설계시 완성 정도, 작업 중 수정 및 추가한 정도는?
    - 처음에 backend 완성 후 시작, 추후에 빼먹은거 추가 작업
    - 90% 정도? 완성도로 시작
    - 프론트 및 앱 시작하면서 일부 수정
- 프론트 작업 소요 기간
    - 약 8일?
- Context Provider가 위치하는 기준은? 
    - 적절한 지역으로 묶어서!
- 컴포넌트 재사용 방법에 대해서
    - styeld와 리액트 컴포넌트를 적절하게 쪼개서 활용하기
- 마크다운 어떻게 넣었나요
    - marked npm 패키지
    - github 마크다운 css 스타일 
- 컴포넌트 생명주기
    - Hook으로 학습을 시작하기보다는 Class Component로 시작하자
