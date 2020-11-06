## 고민거리
- 완성은 가능한 것인가..?
- 기업 프로젝트도 이번 프로젝트와 비슷하게 요구사항이 나온다면.. 
- 애플 로그인 시 정보를 주지 않는다면 어떤 방식으로 사용자에게 받아야 할까?

## 17조
- 라이브러리 markdownView 
- 서버에서 data를 reload 했을 경우, select가 되지 않는 현상
- toolbar 추가 시 constraint error
- 댓글 view 에서 visual effect view가 커지면 nav뒤로갈까? => 뒤로감.... 
    - 해결 키워드 : swift uiapplication keywindow
- label사이즈를 글자 사이즈 크기에맞춰 label이 커졌다 줄어졌다 하도록 하는 방식
- visual effect view가 collection view위에 있어 터치가 되지 않는 현상 -> self.visualEffectView.isUserInteractionEnabled = false


## 19조
- bottom card VC을 상위 VC에 임배딩 하는 방식으로 구현을 하니, 상단의 navigation bar에 가리는 현상이 발생
    - UIApplication의 key window를 활용하여 key window에 addSubview() 하여 해결
    ``` Swift
    let window = UIApplication.shared.windows.filter { $0.isKeyWindow }.first
	window?.addSubview(bottomVC.view)
    ```
- editButtonItem이 내장 되어 있다!! 
내장되어 있는 editButtonItem 사용 시, setediting 메서드가 호출되어 자동으로 전환이 가능하다.
~~~ swift 
override func setEditing(_ editing: Bool, animated: Bool) {
        super.setEditing(editing, animated: animated)
        
        collectionView.isEditing = editing
        collectionView.allowsSelectionDuringEditing = editing
        collectionView.allowsMultipleSelectionDuringEditing = editing
}
~~~

- 애플 로그인을 할 경우엔, 회원가입 페이지
    - 깃허브에서 로그인할 땐 원하는 정보가 반환되지만, 애플에서는 로그인했을 때 회원가입이 필요하다!!