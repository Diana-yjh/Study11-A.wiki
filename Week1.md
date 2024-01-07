# Optional

## 🍎냠냠. 실험1
Optional Binding

#### * 상품리스트 
```swift
var productList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]
```

1. if let
```swift
if let product = productsList[i] {
        // 새로운 변수에 Optional 값을 넣어서... 만약 nil이 아니라면 해당 조건이 참이므로, 아래의 print문을 출력하게 된다.
        print("\(i)번 상품은 \(product)입니다.")
    } else {
        // 새로운 변수에 nil 값이 들어가게 된다면, 아래의 print문이 출력하게 된다.
        print("값이 없습니다.")
    }
```

2. guard let
```swift
func testFunc(number: Int) {
    guard let product = productsList[number] else {
        return print("값이 없습니다.")
    }
```

3. switch case
```swift
switch productsList[2] {
case let product2?:
    print("2번 상품은 \(product2)입니다.")
    break
default:
    print("2번 상품은 존재하지 않습니다.")
    break
}
```

4. Nil-Coalescing
```swift
let product = productList[index] ?? "야곰"
print("\(index)번 상품은 \(product) 입니다")
```

5. Uncondtinal Unwrapping
```swift
let product5 = productsList[5]!
print("5번 상품은 \(product5)입니다.")
```

### 🤔 더 생각해볼까? Optional Chaining!
***
위의 예제 코드의 productsList의 type이 Array<Optional(String)>로 Optional Chaining을 설명하기 어렵기 때문에, productsList의 type을 Optional(Array<Optional(String)>)로 만들어 Optional Chaining을 진행해보았습니다.

```swift
var productList: [String?]? = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"] // Optional(Array<Optional(String)>)
```
위의 코드대로 배열에 옵셔널을 감싸면 Optional Chaining 사용이 가능합니다. 

```swift
productList?.first // 반환되는 값은 Optional("볼펜")
```

## 🍌냠냠. 실험2
Optional을 활용한 경우 예외사항 처리

<details>
<summary>1. Prism</summary>

```swift
func buy(productNumber: Int) {
    if !(0..<productsList.count ~= productNumber) {
        print("Failed to buy(Invalid product number)")
        return
    }
    
    if budget < 1000 {
        print("Failed to buy(Out of budget)")
        return
    }
    
    guard let _ = productsList[productNumber] else {
        print("Failed to buy(Sold out)")
        return
    }
            
    budget -= 1000
    productsList[productNumber] = nil
    print("Successfully purchased!")
}
```
</details>


<details>
<summary>2. Diana</summary>

```swift
func buy(productNumber: Int){
        guard productNumber < productList.count else {
            print("존재하지 않는 상품입니다!")
            return
        }
        
        guard let _ = productList[productNumber] else {
            print("품절된 상품입니다!")
            return
        }
        
        budget -= 1000
        productList[productNumber] = nil
        
        print("구매에 성공하였습니다!")
    }
```
</details>

<details>
<summary>3. Danny</summary>

```swift
func buy(productNumber: Int) {
    if productNumber > 5 || productNumber < 0 {
        return
    }
    
    if let product = productsList[productNumber] {
        print("\(product) 물건을 구매하셨습니다.")
        productsList[productNumber] = nil
        budget -= 1000
    } else {
        print("해당 물품이 모두 소진되었습니다.")
    }
}
```
</details>

## 📖 참고자료
https://developer.apple.com/documentation/swift/optional



