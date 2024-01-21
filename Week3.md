# MVC

## 🍎냠냠. 실험1
모델 타입을 활용해 앱을 구성해봅시다.<br>

1. Storyboard에 위치해있는 화면 요소를 코드 영역에서 활용해봅시다.
2. '이름, 전화번호’를 프로퍼티로 갖는 구조체 Registrant 구조체를 생성해봅시다.
3. 이름, 전화번호 TextField 에 입력한뒤 지금 등록하기 버튼을 누르면 모델 타입(Registrant)의 인스턴스가 생성될 수 있도록 합시다.
4. 등록확인하기 버튼을 누르면 등록 정보의 '준비중입니다.' Label에 새로 등록한 정보가 표현되도록 구성합시다.

```swift
@IBAction func hitCheckButton(_ sender: Any) {
        guard let lastRegistrantContent = registrantList.last else {
            print("등록된 값을 한번 더 확인 해 주세요!")
            return
        }
        
        nameLabel.text = lastRegistrantContent.name
        phoneNumberLabel.text = lastRegistrantContent.phoneNumber
    }
    
    func register() {
        guard let nameText = nameTextField.text else {
            print("이름을 입력 해 주세요!")
            return
        }
        
        guard let phoneNumberText = phoneNumberTextField.text else {
            print("전화번호를 입력 해 주세요!")
            return
        }
        
        let registrant = Registrant(name: nameText, phoneNumber: phoneNumberText)
        registrantList.append(registrant)
    }
```

- - -

## 🍌냠냠. 실험2
1. 주석을 사용해 ViewController 파일 내부에서 View와 Controller를 나누어봅시다.
2. 왜 Cocoa MVC 패턴은 View와 Controller를 분리하기 어려운 것인지, 설명해봅시다.
 - ***관련 공식 문서를 읽고, 정리 필요***
3. StoryBoard는 MVC 패턴의 관점에서 View라고 볼 수 있을까요? 자신만의 근거를 들어 생각해봅시다.
 - Diana 의견: 유저에게 보이는 것 뿐만아니라, 뷰와 뷰 사이의 연결관계를 지정할 수 있다는 점에서 컨트롤러의 역할도 겸업할 수 있다고 생각합니다. 따라서 View라고 단정지을 수 없다고 생각합니다.
 - Prism 의견: To be Continue...
 - Danny 의견: StoryBorad는 View와 View사이의 연결관계 그리고, View Controller와 View Controller와의 연결관계 등 다양한 순서 흐름도를 보여주고 있는 Canvus와 같다고 생각합니다. 그러므로, 단순히 사용자에게 보여지는 하나의 화면인 View라고 볼 수는 없다고 생각합니다. 
 - Gama 의견: 앱 안에서 직접 사용자에게 보여지고 상호작용이 이루어지는 게 뷰라고 생각하고 사용자에게 보여지는 화면인 스토리보드는 뷰라고 생각합니다. 


## 🍓냠냠. 실험3
때로는 인스턴스의 프로퍼티가 변경되었을 때, 프로퍼티의 외부에서 이를 알아차리고 동작을 수행해야하는 경우가 있습니다.<br>
우리는 기존에 IBAction을 활용해 버튼을 눌렀을 때 Label에 값이 들어가도록 구현하였습니다. 이번에는 같은 동작을 Notification Center를 활용해서 구현해봅시다.<br>

1. 등록 확인하기 버튼은 다음 실험에서 사용하지 않습니다.
2. Notification Center를 생성하고, Observer를 등록합니다.
3. 지금 등록하기 버튼을 눌렀을 때, NotificationCenter에 알림이 전송됩니다.
4. Observer를 활용해 Label에 원하는 값을 표현합시다.

<details>
<summary>1. Prism</summary>

```swift
override func viewDidLoad() {
        super.viewDidLoad()
        
        center.addObserver(self,
                           selector: #selector(self.register),
                           name: Notification.Name("Register"),
                           object: nil)
    }
    
    @IBAction func hitRegisterButton(_ sender: Any) {
        center.post(name: Notification.Name("Register"), object: nil)
    }
    
    @objc func register(notification: NSNotification) {
        let registrant = Registrant(name: nameTextField.text!, phoneNumber: phoneNumberTextField.text!)
        
        nameLabel.text = registrant.name
        phoneNumberLabel.text = registrant.phoneNumber
    }
```
</details>

<details>
<summary>2. Diana</summary>

```swift
override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        NotificationCenter.default.addObserver(self,
                                               selector: #selector(didReceiveRegisterInfo),
                                               name: Notification.Name("RegisterNotification"),
                                               object: nil)
    }

    @IBAction func hitRegisterButton(_ sender: Any) {
        register()
    }
    
    func register() {
        ~
        
        let registrant = Registrant(name: nameText, phoneNumber: phoneNumberText)
        NotificationCenter.default.post(name: Notification.Name("RegisterNotification"), object: nil, userInfo: nil)
    }
    
    @objc func didReceiveRegisterInfo(_ notification: Notification) {
        guard let lastRegistrantContent = registrantList.last else {
            print("등록된 값을 한번 더 확인 해 주세요!")
            return
        }
        
        nameLabel.text = lastRegistrantContent.name
        phoneNumberLabel.text = lastRegistrantContent.phoneNumber
    }
```
</details>

<details>
<summary>3. Danny</summary>

```swift
    @IBAction func hitRegisterButton(_ sender: Any) {
        NotificationCenter.default.addObserver(self, selector: #selector(register), name: Notification.Name("hitRegister"), object: nil)
        
    }
    
    @IBAction func hitCheckButton(_ sender: Any) {
        NotificationCenter.default.post(name: Notification.Name("hitRegister"), object: nil)
    }
    
    @objc func register() {
        let registrant: Registrant = Registrant(name: nameTextField.text, phoneNumber: phoneNumberTextField.text)
        registrantList.append(registrant)
        nameLabel.text = registrantList.last?.name
        phoneNumberLabel.text = registrantList.last?.phoneNumber
    }
```
</details>

<details>
<summary>4. Gama</summary>

</details>

## 📖 참고자료
1. [왜 _sender: Any 인가?](https://stackoverflow.com/questions/61061498/is-there-a-reason-to-ever-choose-sender-any-when-creating-an-ibaction-in-swift)
2. [Notification Center는 왜 어려운가?](https://developer.apple.com/documentation/foundation/notificationcenter)
3. Custom View란 무엇입니까?
4. [Cocoa란?](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CocoaFundamentals/WhatIsCocoa/WhatIsCocoa.html)
5. [MVC](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/Model-View-Controller/Model-View-Controller.html#//apple_ref/doc/uid/TP40010810-CH14)
