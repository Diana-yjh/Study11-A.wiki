# Optional

## 🍎냠냠. 실험1
Type(타입)을 정의해봅시다.

#### * 상품리스트 
```swift
//야곰 아카데미 샵에서 판매 중인 굿즈 리스트
var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]

// 구매하기 위한 캠퍼의 예산과 구매하기 위한 메서드
var budget: Int = 2000

func buy(productNumber: Int) {
	...
}
```
### 1. productsList 라는 변수를 프로퍼티로 갖는 타입 Shop을 생성해 봅시다.
```swift
1. struct 
struct Shop {
    private var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
    let name: String
    
    init(name: String) {
        self.name = name
    }

    ...
}

2. class

class Shop {
    private var productList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]

    ...
}
```
### 2. budget 변수를 프로퍼티로 갖고, buy(productNumber:) 메서드를 갖는 타입 Camper를 생성해 봅시다.

### 3. 두 개의 Shop 인스턴스를 만들고, 한 명의 Camper 인스턴스를 만들어 각 샵에서 물건을 하나씩 구매해 봅시다.

### 4. 필요시 buy(productNumber:) 메서드의 파라미터를 수정해도 괜찮습니다.


## 🍌냠냠. 실험2
인스턴스가 서로 객체지향적으로 소통할 수 있도록 해봅시다

<details>
<summary>1. Prism</summary>

```swift

```
</details>


<details>
<summary>2. Diana</summary>

```swift
```
</details>

<details>
<summary>3. Danny</summary>

```swift
//
//  main.swift
//  TypeProject
//
//  Created by danny on 1/13/24.
//

struct Shop {
    private var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
    let name: String
    
    init(name: String) {
        self.name = name
    }
    
    mutating func returnProduct(productNumber: Int) -> String?{
        if productsList[productNumber] == nil {
            return nil
        } else {
            let selectedProduct = productsList[productNumber]
            changeProductToNil(productNumber: productNumber)
            return selectedProduct
        }
    }
    
    mutating private func changeProductToNil(productNumber: Int) {
        productsList[productNumber] = nil
    }

}

struct Manager {
    private var managerName: String
    
    init(managerName: String) {
        self.managerName = managerName
    }
}

struct Camper {
    private var budget: Int = 2000
    
    mutating func buy(productNumber: Int, selectedShop: Shop) {
        var camperProductNumber: Int = productNumber
        var camperSelectedShop: Shop = selectedShop
        
        if productNumber > 5 || productNumber < 0 {
            return print("잘못된 입력입니다.")
        } else if budget == 0 {
            return print("예산이 초과되었습니다.")
        }
        
//        guard let product = camperSelectedShop.returnProduct(productNumber: camperProductNumber) else {
//            return
//        }
        
        if let product = camperSelectedShop.returnProduct(productNumber: camperProductNumber) {
            print("\(camperSelectedShop.name)샵에서 \(product) 물건을 구매하셨습니다.")
            budget -= 1000
            print("남은 예산은 \(budget)원 입니다.")
        } else {
            print("해당 물품이 모두 소진되었습니다.")
        }
    }
}

let yagomShop = Shop(name: "yagomShop")
let dannyShop = Shop(name: "dannyShop")

var camper = Camper()

camper.buy(productNumber: 0, selectedShop: yagomShop) // 볼펜 물건을 구매하셨습니다. 남은 예산은 1000원 입니다.
camper.buy(productNumber: 0, selectedShop: dannyShop)
camper.buy(productNumber: 0, selectedShop: yagomShop) // 해당 물품이 모두 소진 되었습니다.

camper.buy(productNumber: 1, selectedShop: dannyShop)
camper.buy(productNumber: 1, selectedShop: dannyShop)
camper.buy(productNumber: 1, selectedShop: dannyShop)

camper.buy(productNumber: 6, selectedShop: dannyShop) // 잘못된 입력입니다.
```
</details>
<summary>4. gama</summary>

```swift
```
</details>


프로토콜 구조체 상속과 같은 개념??!!
클래스와 구조체의 차이!!

## 📖 참고자료




