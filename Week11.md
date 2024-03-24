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

```swift
typealias WattPerHour = Int
typealias Watt = Int

protocol Chargeable {
    var maximumWattPerHour: WattPerHour { get }
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour
}
```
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

```swift
//MacBook.swift

struct MacBook: Portable {
    let permitChargeWattPerHour: WattPerHour
    let currentStoredBatterySize: WattPerHour
    let maxBatterySize: WattPerHour = 100
    
    func chargeBattery(charger: Chargeable) {
        let chargerWattPerHour = charger.convert(chargeableWattPerHour: permitChargeWattPerHour)
        let needChargeWattPerHour = maxBatterySize - currentStoredBatterySize
        let chargeHour = Double(needChargeWattPerHour) / Double(chargerWattPerHour)
        print("충전에 걸린 시간은 약 \(chargeHour)시간 입니다.")
    }
}

// Charger.swift

import Foundation

struct Charger: Chargeable, Portable {
    var maximumWattPerHour: WattPerHour
    
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour {
        if chargeableWattPerHour <= maximumWattPerHour {
            return chargeableWattPerHour
        } else {
            return maximumWattPerHour
        }
    }
}

let charger1 = Charger(maximumWattPerHour: 5)
let charger2 = Charger(maximumWattPerHour: 18)

```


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
<summary>Bag 구조체 타입, Protable 프로토콜 타입 코드</summary>

```swift
protocol Portable {}

struct Bag {
    private var items: [Portable] = []
    
    mutating func put(item: Portable) {
        items.append(item)
    }
    
    func showItems() {
        print(items)
    }
}
```

</details>
</br>

✅ Gray
<details>
<summary>Bag 구조체 타입, Protable 프로토콜 타입 코드</summary>

```swift

```

</details>
</br>


## 🔍 고민했던 부분
1. Protocol은 왜 사용해야하고, 어떻게 사용될까요?
 - 메서드, 프로퍼티 그리고 특정 작업이나 기능의 부분이 적합하게 사용할 수 있도록 다른 요구사항을 받을 수 있는 청사진을 만들기 때문에 프로토콜을 사용해야 합니다. 
2. 왜 POP(Protocol Oriented Programming)를 활용하면 협업이 쉬워진다고 이야기하는 것일까요?
 - 실체화된 타입이 아닌 Protocol을 통해 추상화한 타입에 의존하게해 상위 계층이 하위 계층의 구현으로부터 독립되게 할 수 있어 모듈의 분리가 용이해지기 때문에 협업에 용이하다.
3. git merge 충돌 이슈에 대한 고민
 - MacBook 브랜치와 Charger 브랜치를 main 브랜치에 merge를 할 때, MacBook 프로젝트와 Charger 프로젝트에 명시되어 있는 내용이 상이하기 때문에 merge 충돌 이슈가 발생했었습니다. 이를 해결하기 위해서는 해당 프로젝트 디렉터리에 있는 project.pbxproj를 편집기를 통해서 충돌되는 내용을 수동으로 넣어줘야만 정상적으로 머지를 할 수 있게 되었습니다.

