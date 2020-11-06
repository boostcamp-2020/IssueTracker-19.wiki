# 🔊 11.06(금) 지정 3주-(2주차) 피어세션

## 🔥 Group 3

---

## 1. 겪고 있는 문제

- 컴포넌트 나누는 문제
  - 안나눌라니 코드가 너무 방대해짐. 나눌라니 파일이 과하게 많이 분리됨
  - => 컴포넌트 폴더안에 내부 폴더를 만들어서 짜잘한 컴포넌트로 분리를 시켜서 관리해주면 좋을 것 같습니다.

- Store 관리 문제
    - 지역적으로 관리하는 방법을 사용하는 것이 괜찮은가 ..?
    - => 전역적으로 관리해주면 필요없는 렌더링이 발생할 수 있기 때문에 지역적으로 상황에 맞게 관리해줘도 좋을 것 같습니다.


- css style 적용 문제
    - css파일로 관리하는데 너무 코드가 복잡하고, 반복되는 것들이 많이 있습니다..
    - => 공통적으로 사용되는 style들이 많이 있기 때문에 따로 관리해주고, css in js을 사용해서 반복되는 작업을 줄여야할 것 같습니다.

- state 관리 문제
    - 관리할 state가 너무 많이 쌓이는데 어떻게 묶는 것이 좋을까..?
    - => 함께 사용되는 state를 묶어서 이벤트를 걸어두는 방법을 활용해도 좋을 것 같습니다 !


---

## 2. 공유한 내용

- 배경색에 맞는 글자색을 결정하는 코드
- onBlur를 활용한 Modal 닫기, 포커스를 주기 위해 탭 인덱스 설정
    - ref를 modal에 넣고 ref.current.focus() 지정
- 프론트엔드 컨벤션들
    - 파스칼 케이스, export default function(){}
    - styles 밑에 공통 스타일 분리
        - mixin, variables

- 백엔드 issue filter api 처리 방법
    - querystring으로 프론트 요청을 받아 처리

- 이미지 업로드 처리
- 마크다운 이미지 업로드를 했을 때 res로 무엇을 주는지
- Context Api, useContext, useReducer를 활용해서 리덕스 따라하기
- 유용한 vscode 확장 프로그램
    - vscode-styled-components
    - ES7 React/Redux/GraphQL/React-Native snippets
- 배포는 어떻게?
    🚕=3

