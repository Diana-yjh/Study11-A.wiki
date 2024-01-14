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
```swift
1. struct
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
        
        if let product = camperSelectedShop.returnProduct(productNumber: camperProductNumber) {
            print("\(camperSelectedShop.name)샵에서 \(product) 물건을 구매하셨습니다.")
            budget -= 1000
            print("남은 예산은 \(budget)원 입니다.")
        } else {
            print("해당 물품이 모두 소진되었습니다.")
        }
    }
}

2. class
class Camper {
    var budget: Int = 2000

    func buy(productNumber: Int, shop: Shop){
        if budget > 0 {
           let product = shop.manageProduct(productNumber: productNumber )
            print("(product) 구매에 성공하였습니다")
        }
    }
}

```


## 🍌냠냠. 실험2
인스턴스가 서로 객체지향적으로 소통할 수 있도록 해봅시다

<details>
<summary>1. Prism</summary>

```swift
class Shop {
    let name: String
    private var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]

    init(name: String) {
        self.name = name
    }

    func showStock() {
        print("\(name) Shop 재고 현황")
        for (number, product) in productsList.enumerated() {
            if let _ = product {
                print("\(number)번 상품: 재고 있음")
            } else {
                print("\(number)번 상품: 품절")
            }
        }
    }
    
    func sell(number: Int, to: Camper) {
        if to.loadBudget() < 1000 {
            print("Failed to buy(Out of budget)")
            return
        }
        
        if !isValidProductNumber(number: number) {
            print("Failed to buy(Invalid product number)")
            return
        }

        if isSoldOut(number: number) {
            print("Failed to buy(Sold out)")
            return
        }

        to.subtractBudget(amount: 1000)
        makeProductSoldOut(number: number)
        print("Product\(number) successfully purchased from \(name) Shop!")
        to.showRemainedBudget()
    }
    
    private func isValidProductNumber(number: Int) -> Bool {
        return 0..<productsList.count ~= number ? true : false
    }

    private func isSoldOut(number: Int) -> Bool {
        return productsList[number] == nil ? true : false
    }

    private func makeProductSoldOut(number: Int) {
        productsList[number] = nil
    }
}

class Camper {
    private var budget: Int = 2000

    func buy(productNumber: Int, from: Shop) {
        from.sell(number: productNumber, to: self)
    }
    
    func showRemainedBudget() {
        print("Your remained budget: \(budget)")
    }
    
    func loadBudget() -> Int {
        return budget
    }
    
    func subtractBudget(amount: Int) {
        budget -= 1000
    }
}

let shop1 = Shop(name: "Alice")
let shop2 = Shop(name: "Bob")

let camper = Camper()

camper.buy(productNumber: 3, from: shop1)
camper.buy(productNumber: 5, from: shop2)
print()
shop1.showStock()
print()
shop2.showStock()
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
<details>
<summary>4. gama</summary>

```swift
//
//  week2.swift
//  Study
//
//  Created by H on 1/14/24.
//

import Foundation

struct Shop {
    private var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
    
    var productsCount: Int {
        return self.productsList.count
    }
    
    mutating func sell(productNumber: Int) -> Bool {
        if let safeProduct = self.productsList[productNumber] {
            print("\(productNumber)번 상품은 존재하는 상품입니다.")
            self.productsList[productNumber] = nil
            return true // 거래 완료
        }
        
        print("\(productNumber)번 상품은 존재하지 않는 상품입니다.")
        return false // 거래 실패
    }
}

struct Camper {
    var budget: Int
    
    mutating func buy(shop: inout Shop, productNumber: Int) {
        print("\(productNumber)번 상품을 선택했습니다.")
        
        if budget <= 0 {
            print("예산이 초과되었습니다.")
            print("------------------------------")
            return
        }
        
        if shop.sell(productNumber: productNumber) {
            self.budget -= 1000
            print("\(productNumber)번 상품을 구매했습니다. (현재 예산: \(budget))")
        } else {
            print("\(productNumber)번 상품을 구매할 수 없습니다. (현재 예산: \(budget))")
        }
        print("------------------------------")
    }
}
```
</details>


## 🤔 더 생각해볼까? 구조체(Struct) VS 클래스(Class)


## 📖 참고자료
- https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes
- https://docs.swift.org/swift-book/documentation/the-swift-programming-language/accesscontrol/


