## 🍎 냠냠, 실험 1
__: Postman 활용해 GET 진행해보기__

우리가 API를 활용해 네트워킹을 진행하기 전에, 먼저 네트워킹이 실제로 API대로 동작하는지를 확인하는 과정이 필요합니다.<br/>
Postman이라는 프로그램은, 코드를 작성하지 않더라도 네트워킹을 진행해볼 수 있도록 돕습니다. 아래의 기능 명세를 바탕으로 직접 Postman을 활용해 테스트를 진행해봅시다.<br/>
[기능 명세서](https://documenter.getpostman.com/view/21303036/2s83znq2Pa#8b98fce2-d9a1-424b-b835-57aaa733d7cf)
[Postman 다운로드](https://www.postman.com/downloads/)

## 🍌 냠냠, 실험 2
__: Xcode 활용해 GET, POST 해보기__

- Swift에서 서버와 통신을 위해서 우리는 크게 세 가지 개념을 알아야 합니다. 아래의 용어들이 무엇인지 파악해봅시다.
  - URLRequest
  - HTTP Method
  - HTTP Header
  - HTTP Body
  - URLSession
  - URLSessionDataTask

- 실제 코드상에서 네트워킹을 해보면서, 과정을 이해해봅시다.
  - 상품 목록을 GET 해봅시다.(GET이 무슨 뜻인지 다시 한 번 상기해보면 좋습니다.)
    - URLRequest 생성
    - URLSession 생성 후, dataTask 메서드를 통해 URLSessionDataTask 객체 반환
    - URLSessionDataTask를 resume
  - POST를 통해 상품을 등록해 봅시다.(Poster, Posting등 우리가 이미 SNS에서 사용하던 POST의 뜻을 상기해보면 좋습니다.)
    - URLRequest를 생성
    - HTTP 관련 정보를 세팅
    - 기능 명세와 관련된 정보를 HTTPHeader에 저장
    - 등록할 정보 (json, image file 등)를 HTTPBody에 저장
    - multipart/form-data 를 통해 POST 하려면 어떤 요소들이 필요한가요?
    - URLSession 생성 후, dataTask메서드를 통해 URLSessionDataTask 객체를 반환
    - URLSessionDataTask를 resume

✅ Prism
<details>
<summary>상품목록 GET 코드</summary>


```swift
func requestItems() {
    let url = URL(string: "http://openmarket.yagom-academy.kr/api/products?page_no=1&items_for_page=10")!
    let task = URLSession.shared.dataTask(with: url) { data, response, error in
        if let error {
            print(error)
        }
        
        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            return
        }
        
        if let data {
            guard let items = try? JSONDecoder().decode(ProductListResponseDTO.self, from: data) else {
                return
            }
            print(items)
        }
    }
    task.resume()
}
```


</details>
</br>

<details>
<summary>상품삭제 URI 조회 POST 코드</summary>


```swift
func requestProductDeleteURI(productID: Int) {
    let url = URL(string: "http://openmarket.yagom-academy.kr/api/products/\(productID)/archived")!
    var urlRequest = URLRequest(url: url)
    urlRequest.httpMethod = "POST"
    urlRequest.allHTTPHeaderFields = [
        "identifier": "c5b13912-43b9-11ed-8b9b-0956155ef06a",
        "Content-Type": "application/json"
    ]
    
    var httpBody = Data()
    
    httpBody.append(#"{"secret": "soobak1234"}"#.data(using: .utf8)!)
    urlRequest.httpBody = httpBody
    
    let task = URLSession.shared.dataTask(with: urlRequest) { data, _, error in
        if let data {
            print(String(data: data, encoding: .utf8)!)
        } else {
            print(error)
        }
    }
    task.resume()
}
```


</details>
</br>

✅ Gray
<details>
<summary>상품목록 GET 코드</summary>


```swift
func getProductList() {
    var urlComponents = URLComponents(string: "http://openmarket.yagom-academy.kr/api/products")
    let pageNo = URLQueryItem(name: "page_no", value: "1")
    let itemsPerPage = URLQueryItem(name: "items_per_page", value: "5")
    
    urlComponents?.queryItems = [pageNo, itemsPerPage]
    
    if let url = urlComponents?.url {
        let task = URLSession.shared.dataTask(with: url) { data, response, error in
            if let error = error {
                print(error.localizedDescription)
            }
            
            guard let httpResponse = response as? HTTPURLResponse,
                  (200...299).contains(httpResponse.statusCode) else {
                print("do not success HTTP response")
                return
            }
            
            if let data,
               let stringData = String(data: data, encoding: .utf8) {
                print(stringData)
            }
        }
        task.resume()
    } else {
        return
    }
}
```


</details>
</br>

<details>
<summary>상품삭제 URI 조회 POST 코드</summary>


```swift
func checkItemDeleteURI() {
    let input = ItemDeleteURI(secret: "soobak1234")
    guard let uploadData = try? JSONEncoder().encode(input) else {
        return
    }
    
    //URL
    let url = URL(string: "http://openmarket.yagom-academy.kr/api/products/72/archived")
    
    //URLRequest 객체 정의
    var request = URLRequest(url: url!)
    request.httpMethod = "POST"
    
    //HTTP메시지 헤더
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")
    request.addValue("c5b13912-43b9-11ed-8b9b-0956155ef06a", forHTTPHeaderField: "identifier")
    
    //URLSession 통해 전송, 응답 처리
    let task = URLSession.shared.uploadTask(with: request, from: uploadData) { (data, response, error) in
        if let error = error {
            print(error.localizedDescription)
            return
        }
        
        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            print("do not success HTTP response")
            return
        }
        
        print("상품 삭제 URL 조회 성공👋")
        if let data,
           let stringData = String(data: data, encoding: .utf8) {
            print(stringData)
        }
    }
    task.resume()
}
```


</details>
</br>

✅ Diana
<details>
<summary>상품목록 GET 코드</summary>


```swift

```


</details>
</br>

<details>
<summary>상품삭제 URI 조회 POST 코드</summary>


```swift

```


</details>
</br>

✅ Danny
<details>
<summary>상품목록 GET 코드</summary>


```swift

```


</details>
</br>

<details>
<summary>상품삭제 URI 조회 POST 코드</summary>


```swift

```


</details>
</br>

## 🔍 고민했던 부분
1. `multipart/form-data`를 통해 POST 하려면 어떤 요소들이 필요한가요?
 - 