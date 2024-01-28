# Singleton Pattern / View Life Cycle
## 🍎냠냠. 실험1
### ViewController 전환 시 호출되는 LifeCycle 관련 메서드를 확인해 봅시다.
1. viewDidload()
- view가 view 계층 메모리에 load 된 다음 호출
2. viewWillAppear()
- view가 보이기 직전 애니메이션과 함께 호출
3. viewDidAppear()
- view가 보인 직후 호출
- 이 함수에서 view의 컨텐츠를 업데이트 하게 해봤더니 약간 부자연스럽게 보임(사용자가 보기에 안좋음)

4. viewWillDisappear()
- view가 사라지는 애니메이션과 함께 호출
5. viewDidDisappear()
- view가 사라진 직후 호출

- 두 번째 View의 Present 방식이 fullscreen이 아닌 경우 두 번째 View를 Dismiss 했을 떄 첫 번째 View의 1, 2, 3은 불리지 않음
  - 부분 present 방식의 modal view는 첫 번째 뷰를 뒤에 blur 처리로 계속 보여지고 있음
- Question: ViewState에서 메모리가 올라가는 시점이 언제일까?
- 의견
  - ViewDidLoad()에서 올라갈 것 같다.
- 결론
  - loadView()에서 올라간다.
  - 남은 의문 override한 loadView() 내부의 super.loadView() 이전에 올라가는가?
```swift
override func loadView() {
// 과연 이 시점에서 view에 값이 할당되는가?
  super.loadView()
}
```

## 🍌냠냠. 실험2
```swift
class PointManager {
    static let shared = PointManager()
    
    private init() {}
    
    var point: Int = 50
}
```
 1. Auto: 자동(현재는 화면 부분만 채우는 modal형식)
 2. FullScreen: 화면 전체를 덮는 풀스크린
 3. Current Context: 현재는 FullScreen과 다를바가 없음
 4. Page Sheet: 현재는 화면 부분만 채움(1과 동일)
 5. Form Sheet: 1, 4와 동일