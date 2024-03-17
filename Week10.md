## 🍎 냠냠, 실험 1
JSON 형식의 파일을 생성해봅시다.</br>
우리는 네트워킹 등의 상황에서 JSON이라는 정해진 형태의 정보로 소통하는 경우가 많습니다. 어떻게 해야 JSON이라는 정해진 형태의 정보로 소통할 수 있을까요?
우리가 다음과 같은 형태의 정보(객체)를 JSON 파일로 직접 만들어 본다면, 어떻게 만들어야 할까요?
```
목표: 캠퍼들의 정보를 표현할 것
표현할 정보: 닉네임(String), 기수(Int), 사용하는 휴대폰 정보(String)
```

✅ Prism
<details>
<summary>CamperInfo 타입 코드</summary>

```swift
struct CamperInfo: Decodable {
    let nickname: String
    let generation: Int
    let device: String
}
```
</details>
</br>

✅ Diana
<details>
<summary>CamperInfo 타입 코드</summary>

```swift
struct Camper: Decodable {
    let nickName: String
    let generation: Int
    let cellPhone: String
    
    private enum CodingKeys: String, CodingKey {
        case nickName = "nick_name"
        case generation
        case cellPhone = "cell_phone"
    }
}
```

</details>
</br>

✅ Danny
<details>
<summary>CamperInfo 타입 코드</summary>

struct CamperInformation: Codable {
    let name: String
    let camperGeneration: Int
    let phoneNumber: String
    
    enum CodingKeys: String, CodingKey {
        case name
        case camperGeneration = "camper_generation"
        case phoneNumber = "phone_number"
    }
}


</details>
</br>

✅ Gray
<details>
<summary>CamperInfo 타입 코드</summary>


```swift
struct PhoneModelInformation: Decodable {
    let name: String
    let group: Int
    let phoneModel: String
    
    enum CodingKeys: String, CodingKey {
        case name
        case group
        case phoneModel = "phone_model"
    }
}
```


</details>
</br>

## 🍌 냠냠, 실험 2
JSON 형식의 파일을 생성해봅시다.</br>
추가한 JSON 파일을 우리의 앱에서 실제로 사용해야한다면 어떻게 불러와야할까요?
아쉽게도 Swift는 자바스크립트가 아니므로 JSON을 곧바로 활용하기는 어렵습니다. 어떤 정보를 우리가 활용할 수 있는 형태의 정보로 변환 시키는 과정을 우리는 Parsing(파싱) 한다고 합니다.
이번에는 우리가 직접 만든 JSON 데이터를 원하는 모델 타입으로 파싱해 print해보는 시간을 가질 것입니다.

✅ Prism
<details>
<summary>JSON 디코드화 관련 코드</summary>

```swift
import UIKit

class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        let myJSONDecoder = JSONDecoder()

        if let url = Bundle.main.url(forResource: "camperInfos", withExtension: "json") {
            do {
                let data = try Data(contentsOf: url)
                let camperInfos = try myJSONDecoder.decode([CamperInfo].self, from: data)
                
                print(camperInfos)
            } catch {
                print("Error Occured")
            }
        }
    }
}
```
</details>
</br>

✅ Diana
<details>
<summary>JSON 디코드화 관련 코드</summary>

```swift
import UIKit

class MyTableViewController: UIViewController {
    @IBOutlet var tableView: UITableView!
    
    var campers: [Camper] = []
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        decodeData()
        
        tableView.delegate = self
        tableView.dataSource = self
    }

    func decodeData() {
        let url = Bundle.main.url(forResource: "myJson", withExtension: "json") ?? URL(fileURLWithPath: "")
        let data = try? Data(contentsOf: url)
        
        let decoder = JSONDecoder()
        campers = try! decoder.decode([Camper].self, from: data!)
    }
}

extension MyTableViewController: UITableViewDelegate, UITableViewDataSource {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return campers.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: "MyCell", for: indexPath) as? MyCell else {
            return UITableViewCell()
        }
        
        cell.setComponents(nickName: campers[indexPath.row].nickName,
                           generation: String(campers[indexPath.row].generation),
                           cellPhone: campers[indexPath.row].cellPhone)
        
        return cell
    }
    
    
}
```

</details>
</br>

✅ Danny
<details>
<summary>JSON 디코드화 관련 코드</summary>

import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        let decoder = JSONDecoder()
        guard let dataAsset: NSDataAsset = NSDataAsset(name: "saturday") else {
            return
        }
        
        print(dataAsset.data)
        
        do {
            let camper = try decoder.decode([CamperInformation].self, from: dataAsset.data)
            for i in 0...camper.count-1 {
                print(camper[i].name)
                print(camper[i].camperGeneration)
                print(camper[i].phoneNumber)
            }
        } catch {
            print("잘못된 입력값입니다.")
        }
    }
}


</details>
</br>

✅ Gray
<details>
<summary>JSON 디코드화 관련 코드</summary>


```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        let jsonDecoder: JSONDecoder = JSONDecoder()
        let phoneModelInfoData = loadPhoneModelInfoData()
        
        if let data = phoneModelInfoData, let decodeData = try? jsonDecoder.decode([PhoneModelInformation].self, from: data) {
            print(decodeData)
        }
    }
}

func loadPhoneModelInfoData() -> Data? {
    guard let jsonPath = Bundle.main.url(forResource: "phoneModelInfo", withExtension: "json") else { return nil }
    do {
        let data = try Data(contentsOf: jsonPath)
        return data
    } catch {
        return nil
    }
}
```


</details>
</br>


## 🔍 고민했던 부분
1. JSON 파일 데이터 추출하는 방법 2가지
 - Bundle URL 이용
```swift
let url = Bundle.main.url(forResource: "myJson", withExtension: "json") ?? URL(fileURLWithPath: "")
        let data = try? Data(contentsOf: url)
        
        let decoder = JSONDecoder()
        campers = try! decoder.decode([Camper].self, from: data!)
```
 - Assets 폴더에 json 파일을 넣어서 활용
```swift
let decoder = JSONDecoder()
        guard let dataAsset: NSDataAsset = NSDataAsset(name: "saturday") else {
            return
        }
```

2. 구조체 프로퍼티 네임과 CodingKeys 열거형 내부의 케이스 네임이 동일해야 한다. 동일하지 않으면 에러 발생한다. 
<img width="834" alt="image" src="https://github.com/Diana-yjh/Study11-A/assets/154333967/6569398e-8243-4778-9f04-96dea5a5b9e4">
