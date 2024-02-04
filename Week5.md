# UML
## 🍎냠냠. 실험
### 작성된 UML을 바탕으로 코드를 작성해봅시다.
1. 클래스 다이어그램을 통해 타입간의 관계를 파악할 수 있다.
2. 시퀀스 다이어그램을 통해 객체간의 소통 방식(흐름)을 파악할 수 있다.

✔️ **클래스 다이어그램의 관계를 쉽게 이해하기**
- 의존 관계(참조)는 'uses'로 쉽게 이해할 수 있다.<br>
: A클래스 내부의 메서드 매개변수로 B클래스를 참조하여 사용하거나, Return 값으로 B클래스를 사용하는 경우 A class uses B class를 의미한다.

- 일반화(상속)는 'is a'로 쉽게 이해할 수 있다.<br>
: A클래스(부모클래스)에서 B클래스(자식클래스)로 상속한 경우 B class is a A class 의 의미이다.

- 직접 연관 관계는 'has a'로 쉽게 이해할 수 있다.<br>
: A 클래스 내부에 B 프로퍼티가 정의되우 있는 경우 A clas has a B property를 의미한다.

- 실체화는 'implements'로 쉽게 이해할 수 있다.<br>
: A클래스에서 B프로토콜 준수하여 실체화하는 경우 A implements B protocol을 의미한다.

![이미지](https://miro.medium.com/v2/resize:fit:720/format:webp/1*TNq1Vasjwr0icRyJOTW9Hw.png)

### 😎 제일 잘한 팀원의 코드 : PRISM
```swift
// CoffeeMenu.swift
enum CoffeeMenu {
    case americano
    case latte
    
    var price: Int {
        switch self {
        case .americano:
            return 4000
        case .latte:
            return 5000
        }
    }
}

// Coffee.swift
class Coffee {
    var kind: CoffeeMenu
    var amount: Int = 1
    
    init(kind: CoffeeMenu) {
        self.kind = kind
    }
}

// Person.swift
class Person {
    var name: String
    var money: Int
    var coffee: Coffee?
    
    init(name: String, money: Int) {
        self.name = name
        self.money = money
    }
    
    func buy(_ menu: CoffeeMenu, at shop: CafeShop) {
        if menu.price <= money {
            money -= menu.price
            
            if coffee?.kind == menu {
                coffee?.amount += 1
            } else {
                coffee = shop.order(menu)
            }
            
            print("내가 가진 커피: \(coffee!.kind) \(coffee!.amount)잔")
        } else {
            print("잔액이 부족합니다.")
        }
    }
}

// CafeManager.swift
class CafeManager: Person {
    func brew(_ menu: CoffeeMenu) -> Coffee {
        return Coffee(kind: menu)
    }
}

// Cafeshop.swift
class CafeShop {
    var manager: CafeManager
    
    init(manager: CafeManager) {
        self.manager = manager
    }
    
    func order(_ menu: CoffeeMenu) -> Coffee {
        return manager.brew(menu)
    }
}
```

```swift
// main.swift
let customer1 = Person(name: "alice", money: 4_500)
let cafeManager1 = CafeManager(name: "bob", money: 100_000)
let ediya = CafeShop(manager: cafeManager1)

customer1.buy(.americano, at: ediya)
customer1.buy(.americano, at: ediya)
customer1.buy(.americano, at: ediya)
customer1.buy(.latte, at: ediya)

```

## 📰 참고자료
[David Wu, Class Diagram to convey the Delegate Pattern, Medium](<https://itnext.io/class-diagram-to-convey-the-delegate-pattern-bca0a8b28d2d>)

- - -
## 👒 프롤로그
<img src="https://github.com/Diana-yjh/Study11-A/assets/139211436/6b8b2949-30b5-4f86-87fe-e8e9a7d9bbac" width="400" />
