## 🍎 냠냠, 실험 1
Protocol은 왜 사용해야하고, 어떻게 사용될까요?<br>
왜 POP(Protocol Oriented Programming)를 활용하면 협업이 쉬워진다고 이야기하는 것일까요?<br>

MacBook이라는 타입과 Charger라는 타입을 만들어, 맥북이 충전될 수 있도록 하려고 합니다.<br>
MacBook이라는 타입과 Charger라는 타입은 서로 다른 Git Branch 에서 구현하기로 했습니다.<br>
즉, 이 두 타입이 서로를 모르는 상태로, 독립적으로 구현될 수 있어야 합니다.<br>
⭐️ 실험 1에선 구체 타입을 생성하지 않고, Protocol만을 생성합니다. ⭐️

✅ Prism
<details>
<summary>Chargable 프로토콜 타입 코드</summary>

```swift
typealias WattPerHour = Int
typealias Watt = Int

protocol Chargable {
    var maximumWattPerHour: WattPerHour { get }
    func convert(chargableWattPerHour: WattPerHour) -> WattPerHour
}
```
</details>
</br>

✅ Danny
<details>
<summary>Chargable 프로토콜 타입 코드</summary>

</details>
</br>

✅ Gray
<details>
<summary>Chargable 프로토콜 타입 코드</summary>

```swift

```
</details>
</br>

## 🍌 냠냠, 실험 2
이제 우리는 협업을 하는 상황을 가정해보겠습니다. MacBook 타입을 만드는 사람(브랜치)과 Charger 타입을 만드는 사람(브랜치)을 구분하는 것입니다. Git Branch를 통해서 말이죠.
Protocol이 완성된 상태에서 Branch 두 개를 생성하고, 각각 MacBook 타입과 Charger 타입을 생성한 후 원래의 브랜치로 Merge할 것입니다. 협업하는 상황을 가정할 뿐, 실험은 혼자서 두 브랜치를 각각 만들어 진행합니다.
Merge 된 이후, 바로 충전이 가능하다면 여러분은 POP 를 활용한 협업을 진행해본 셈입니다. 축하해요!

✅ Prism
<details>
<summary>MacBook, Charger 구조체 타입 코드</summary>

```swift
// MacBook.swift

struct MacBook: Portable {
    let maximumChargeWattPerHour: WattPerHour
    let currentCapacity: WattPerHour
    let maximumCapacity: WattPerHour = 100
    
    func chargeBattery(charger: Chargable) {
        let chargingWatt = charger.convert(chargableWattPerHour: maximumChargeWattPerHour)
        
        if currentCapacity < maximumCapacity {
            let requiredTime = Double(maximumCapacity - currentCapacity) / Double(chargingWatt)
            
            print("충전이 완료되었습니다. 소요된 시간: \(requiredTime)시간")
        } else {
            print("이미 최대로 충전된 상태입니다.")
        }
    }
}
```
```swift
// Charger.swift

struct Charger: Chargable, Portable {
    var maximumWattPerHour: WattPerHour
    
    func convert(chargableWattPerHour: WattPerHour) -> WattPerHour {
        return maximumWattPerHour > chargableWattPerHour ? chargableWattPerHour : maximumWattPerHour
    }
}

let charger5Wh = Charger(maximumWattPerHour: 5)
let charger18Wh = Charger(maximumWattPerHour: 18)
let charger30Wh = Charger(maximumWattPerHour: 30)
let charger96Wh = Charger(maximumWattPerHour: 96)
```

</details>
</br>

✅ Danny
<details>
<summary>MacBook, Charger 구조체 타입 코드</summary>



</details>
</br>

✅ Gray
<details>
<summary>MacBook, Charger 구조체 타입 코드</summary>


```swift

```


</details>
</br>

## 🍉 냠냠, 실험 3
우리가 다음과 같은 가방 타입을 가지고 있다고 생각해봅시다.
```swift
// 들고다닐 수 있는 물품들은 채택이 가능
protocol Portable {}

struct Bag {
    private var items: [Portable] = []
    
    mutating func put(item: Portable) {
        items.append(item)
    }
}

let gucciBag = Bag()
```
카페에서 공부하기 위해선, 맥북과 충전기를 배낭에 들고 다녀야겠죠? 하지만 지금 상태에선 가방에 넣을 수 없겠죠? 어떻게 해결해야할까요?!

✅ Prism
<details>
<summary>Bag 구조체 타입, Protable 프로토콜 타입 코드</summary>

```swift
// Bag.swift

protocol Portable {
    
}

struct Bag {
    private var items: [Portable] = []
    
    mutating func put(item: Portable) {
        items.append(item)
    }
    
    func showItems() {
        items.forEach { print($0) }
    }
}
```
</details>
</br>

✅ Danny
<details>
<summary></summary>

</details>
</br>

✅ Gray
<details>
<summary></summary>

```swift

```

</details>
</br>


## 🔍 고민했던 부분
1. git merge 충돌 이슈에 대한 고민

