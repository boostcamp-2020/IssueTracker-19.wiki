## [Day 1] 10/26

### .success

- Sign in with Github

    HTTP통신을 해야한다는 것은 알았지만, 토큰을 관리하는 것은 처음이라서 방식을 완전히 이해하지 못해서 시간을 많이 소비했다. 

- Github 충돌 체크

    한 프로젝트를 협업 해본 경험이 없어서 충돌이 일어날 수 있는 상황을 가상으로 테스트 해봤다. 

- GET과 POST

    Sign in with Github 기능 구현 도중 HTTP 요청 방식을 POST로 설정하여 문제가 발생했었다. [github docs]([https://api.github.com/user](https://api.github.com/user)) 상에는 GET 방식으로 호출하도록 나와있었지만, 잘못 설정한 POST 요청의 첫 응답이 정상적이라고 생각하고 그대로 구현했었다. 이후 두번째, 세번째 요청의 응답은 기대하던 것과 달랐고, GET 방식으로 정정하여 해결하였다. 

    POST 방식으로 첫 번째 응답과 다르게, 나머지 응답이 정상 처리가 되지 않은 원인은 서버에 대한 이해가 있어야 알 수 있을 것 같다. 

### .fail

- Sign in with Apple

    애플의 new feature에 대한 이해가 부족하여 구현하지 못함. 학습시간이 필요하다고 판단되어 보류.

    애플의 샘플코드를 봤을 때, AppleIDCredential로 정보를 가져와서 appleIDCredential.user의 정보가 keyChain에 존재한다면 바로 다음 화면으로 넘어가는 방식이다. 문제점은 이 방식이 토큰을 통해 관리하는 방식이 아니라는 점이고, 한번만 로그인을 한다면 시간이 얼마나 지난 것과는 상관없이 다음 화면으로 넘어간다.

     토큰으로 관리해야 한다는 요구사항이 있었기 때문에, 토큰을 관리하는 방식에 대해 학습할 필요가 있다.

## [Day 2] 10/27

### .success

- 아이디/비밀번호 제약사항 검증

    로그인 시 입력하는 아이디와 비밀번호에는 6~12 자리의 문자를 입력할 수 있는 조건이 있는데, 이를 만족하지 못하면 경고창을 띄워 사용자에게 알려주도록 구현하였다.

- CollectionView Layout

    처음엔 xib로 Custom Cell을 구현하려고 했으나, autoLayout을 하면 자꾸 Cell의 크기가 의도치 않게 변경되어 코드로 frame을 설정하는 방식으로 구현했다.

- Floating Button

    root view의 child로 collection view가 있는데, storyboard 상에서 button을 root view의 subview로서 추가하여 상단에 보이게 하는 방법을 알지 못해서 일단은 코드로 구현하였다. 시간적 여유가 있다면 interface builder에서 구현할 수 있는 방법을 알아낼 것이다.

- label border

     label은 입력된 text의 크기에 맞게 width와 height가 자동으로 변동되는데, 코드로 label을 추가하다 보니 frame을 설정할 때 width와 height에 어떤 값을 줘야 할지 막막 했다. 

     하지만, intrinsicContentSize.width 을 통해 해결할 수 있었다. intrinsicContentSize.width는 입력된 text 크기에 맞게 설정된 width 였다. 

     border 속성을 추가하면, 너무 width가 딱 맞게 설정되는 현상이 있어서 intrinsicContentSize.width 보다 좀 더 크게 width를 설정해줬다.

### .fail

- CollectionView swipe delete

    현재 검색해서 찾아낸 결과로는, CollectionView에서 swipe를 통해 delete를 처리하기 위해선 compositional Layout을 적용해야만 했다. 현재는 flowLayout으로 이미 적용을 마친 상태고, 당장 적용하기 위해선 compositional Layout에 대한 이해가 필요했고, 선택 요구사항이기 때문에 보류 항목으로 분류했다.

## [Day 3] 10/28

### .success

- Code Convention 적용

    SwiftLint를 적용하고, Code Convention에 맞게 code를 수정했다. 

- 협업 규칙 확립

    2일동안의 pair programming을 시도해본 결과, 생각하지 못했던 여러가지 문제점에 대해 고민 해봤다.

     확실한 규칙이 확립되어 있지 않아서 뭔가 시간을 효율적으로 사용하지 못했다. 그래서 협업 규칙에 대해 자세하게 논의 해봤고, pair programming 규칙과 ground rule에 대한 문서를 작성했다. [https://github.com/boostcamp-2020/IssueTracker-19/wiki/[team19]-iOS-협업-규칙](https://github.com/boostcamp-2020/IssueTracker-19/wiki/%5Bteam19%5D-iOS-%ED%98%91%EC%97%85-%EA%B7%9C%EC%B9%99)

### .comment
- [issue-6](https://github.com/boostcamp-2020/IssueTracker-19/issues/6) 구현을 위해 다음 내용 학습
   - Diffable DataSource [링크](https://www.raywenderlich.com/8241072-ios-tutorial-collection-view-and-diffable-data-source)
   - Compositional Layout [링크](https://www.raywenderlich.com/5436806-modern-collection-views-with-compositional-layouts)

## [Day 4] 10/29

### **.success**

- [이슈 다중 선택 편집 화면](https://github.com/boostcamp-2020/IssueTracker-19/issues/8)
- [스와이프](https://github.com/boostcamp-2020/IssueTracker-19/issues/6)

### **.fail**

- [이슈 세부 항목 타이틀 뷰](https://github.com/boostcamp-2020/IssueTracker-19/issues/5)
    - 0.5MD 의 짧은 작업이지만, 구현에 익숙하지 않아 시간이 오래 걸렸음.

### .comment

- 협업 룰의 보완이 필요한 듯 하다.

## [Day 5] 10/30

### **.fix**

- Sign in with Github 버튼 동작 시 다음 뷰가 먼저 보여지는 버그

    NotificationCenter를 사용해서 로그인 되는 시점에 화면을 전환

## [Day 6] 11/02

### **.success**

- list collection view 추상화
    - 여러개의 뷰 컨트롤러가 비슷한 레이아웃을 갖기 때문에, 이를 추상화하여 코드 재사용

### **.fix**

- CollectionViewListCell bug fix
    - 선택모드에서 선택 했을 경우, 뒷배경의 색상이 존재하지 않게 설정해줬다.

## [Day 7] 11/03

### **.success**

- 이슈 추가 화면 레이아웃 구성
- 레이블 페이지 레이아웃 구성
- 필터 페이지 초기 레이아웃 구성( collectionView 미구현 )
- 레이블 수정 및 추가 페이지 레이아웃 구성( color picker 미구현)
- 마일스톤 목록 페이지 레이아웃 구성

### **.fix**

- 툴바 추가(나름 성공적).

### .comment

오늘은 끝내자...

## [Day 8] 11/04

### .success

- 마일스톤, 레이블 수정/편집 화면
- 필터 화면 레이아웃 구성

### .comment

- 어제 못한 내용 마무리

## [Day 9] 11/05

### .success

- 도커 서버 이용 API 통신 테스트
- 디코딩 모델 구현

## [Day 10] 11/06

### .fix

- 하단 툴바 사이즈 조정