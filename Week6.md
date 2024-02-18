# 🍎냠냠. 실험 1
SOLID 원칙을 준수하도록, 작성했던 코드를 리팩토링 할 수 있다.

## ✅ Prism
- 수정 시 고려한 부분
기존의 코드 작성 시 절차적으로 프로그래밍 했었던 코드를 최대한 SOLID를 준수하도록 했습니다. SRP를 제외한 다른 원칙은 이 프로젝트에 적용하기에 적절하지 않아 SRP를 준수하는 것 위주로 코드를 리팩토링했습니다.

<details>
<summary>Before</summary>
    
- main.swift
```swift
func main() {
    typealias ContactInfoTuple = (name: String, age: String, phone: String)
    var contactsArr: [ContactInfoTuple] = []

    while(true) {
        print("1) 연락처 추가 2) 연락처 목록보기 3) 연락처 검색 x) 종료")
        print("메뉴를 선택해주세요 : ", terminator: "")

        switch readLine()! {
        case "1":
            print("연락처 정보를 입력해주세요 : ", terminator: "")
            let trimmedInput = readLine()!.split(separator: " ").joined()

            if trimmedInput == "" {
                print("아무것도 입력되지 않았습니다. 입력 형식을 확인해주세요.")
                break
            }

            let inputRegex = #/(?<name>[^/]+)/(?<age>[^/]+)/(?<phone>[^/]+)/#

            if let match = trimmedInput.wholeMatch(of: inputRegex) {
                let inputName = String(match.name)
                let inputAge = String(match.age)
                let inputPhone = String(match.phone)

                let ageRegex = #/\d+/#
                let phoneRegex = #/\d{2,3}-\d{3,4}-\d{4}/#

                if inputAge.wholeMatch(of: ageRegex) == nil {
                    print("입력한 나이정보가 잘못되었습니다. 입력 형식을 확인해주세요.")
                } else if inputPhone.wholeMatch(of: phoneRegex) == nil {
                    print("입력한 연락처정보가 잘못되었습니다. 입력 형식을 확인해주세요.")
                } else {
                    contactsArr.append((name: inputName, age: inputAge, phone: inputPhone))
                    contactsArr.sort { $0.name < $1.name }
                    print("입력한 정보는 \(inputAge)세 \(inputName)(\(inputPhone))입니다.")
                }
            } else {
                print("잘못된 입력 형식입니다.")
            }

            break
        case "2":
            for contacts in contactsArr {
                print("- \(contacts.name) / \(contacts.age) / \(contacts.phone)")
            }

            break
        case "3":
            print("연락처에서 찾을 이름을 입력해주세요 : ", terminator: "")

            let nameToFind = readLine()!
            var isNameExist = false

            for contacts in contactsArr {
                if contacts.name == nameToFind {
                    isNameExist = true
                    print("- \(contacts.name) / \(contacts.age) / \(contacts.phone)")
                }
            }

            if !isNameExist {
                print("연락처에 \(nameToFind) 이(가) 없습니다.")
            }

            break
        case "x": // 종료
            return
        default:
            break
        }
    }
}

main()
```

</details>
    
<details>
<summary>After</summary>

- InputError.swift
```swift
enum InputError: Error {
    case emptyInput
    case invalidInput
    case invalidAgeForm
    case invalidPhoneForm
}
```

- Contact.swift
```swift
struct Contact {
    var name: String
    var age: String
    var phone: String
}
```
    
- Menu.swift
```swift
enum Menu: String {
    case addContact = "1"
    case showContact = "2"
    case findContact = "3"
    case terminate = "x"
}
```

- ContactManager.swift
```swift
struct ContactManager {
    private(set) var contacts: [Contact] = []
    
    init() {
        runContactManager()
    }
    
    private mutating func runContactManager() {
        let menu = getMenuFromUser()
        
        switch menu {
        case .addContact:
            addContact()
        case .showContact:
            showContact()
        case .findContact:
            findContact()
        case .terminate:
            return
        }
        
        runContactManager()
    }
    
    private func getMenuFromUser() -> Menu {
        print("1) 연락처 추가 2) 연락처 목록보기 3) 연락처 검색 x) 종료")
        print("메뉴를 선택해주세요 : ", terminator: "")
        
        let menu = Menu(rawValue: readLine()!)
        
        if let menu = menu {
            return menu
        } else {
            return getMenuFromUser()
        }
    }
    
    private mutating func addContact() {
        do {
            let contact = try getContactFromUser()
            
            contacts.append(contact)
            contacts.sort { $0.name < $1.name }
        } catch InputError.emptyInput {
            print("아무것도 입력되지 않았습니다. 입력 형식을 확인해주세요.")
        } catch InputError.invalidAgeForm {
            print("입력한 나이정보가 잘못되었습니다. 입력 형식을 확인해주세요.")
        } catch InputError.invalidPhoneForm {
            print("입력한 연락처정보가 잘못되었습니다. 입력 형식을 확인해주세요.")
        } catch {
            print("잘못된 입력 형식입니다.")
        }
    }
    
    private func showContact() {
        contacts.forEach { print("- \($0.name) / \($0.age) / \($0.phone)") }
    }
    
    private func findContact() {
        print("연락처에서 찾을 이름을 입력해주세요 : ", terminator: "")
        
        let nameToFind = readLine()!
        
        let filteredContacts = contacts.filter { $0.name == nameToFind }
        
        if filteredContacts.isEmpty {
            print("연락처에 \(nameToFind) 이(가) 없습니다.")
        } else {
            filteredContacts.forEach { print("- \($0.name) / \($0.age) / \($0.phone)") }
        }
    }
    
    private func getContactFromUser() throws -> Contact {
        print("연락처 정보를 입력해주세요 : ", terminator: "")
        let trimmedInput = readLine()!.split(separator: " ").joined()

        if trimmedInput == "" {
            throw InputError.invalidInput
        }
        
        let inputRegex = #/(?<name>[^/]+)/(?<age>[^/]+)/(?<phone>[^/]+)/#
        
        guard let match = trimmedInput.wholeMatch(of: inputRegex) else {
            throw InputError.invalidInput
        }
        
        let inputName = String(match.name)
        let inputAge = String(match.age)
        let inputPhone = String(match.phone)

        let ageRegex = #/\d+/#
        let phoneRegex = #/\d{2,3}-\d{3,4}-\d{4}/#

        if inputAge.wholeMatch(of: ageRegex) == nil {
            throw InputError.invalidAgeForm
        } else if inputPhone.wholeMatch(of: phoneRegex) == nil {
            throw InputError.invalidPhoneForm
        } else {
            return Contact(name: inputName, age: inputAge, phone: inputPhone)
        }
    }
}
```
</details>
    
## ✅ Diana
- 수정 시 고려한 부분
이전 코드에서는 하나의 객체가 연락처 전반의 모든 데이터와 기능들을 가지고 있었기 때문에 SOLID의 SRP를 주로 고려하여 하나의 객체는 하나의 일만 하도록 수정하였습니다.

<details>
<summary>Before</summary>

- main 파일 

``` swift
class ManageContact {//Main에 class를 생성
    typealias ContactType = (name: String, age: String, phone: String)
    
    var contactsArr: [ContactType]
    
    init(contactsArr: [ContactType]) {
        self.contactsArr = contactsArr
    }
}

let manageContact = ManageContact(contactsArr: [])
manageContact.showContactMenu()
```
    
- showContacts 파일


```swift
extension ManageContact {//Extension을 사용하여 모든 로직을 하나의 클래스 내부에 구현
    func verifyContactInfo() { }
    
    //MARK: - 나이 형식 체크
    func checkAge(age: String) -> Bool {}
    
    //MARK: - 연락처 형식 체크 ("02"를 Int로 변환 시 "2"가 됨 -> 자리 수 변경)
    func checkPhoneNum(num: String) -> Bool {}
}
```
    
- manageContact 파일
    
    
```swift
extension ManageContact {
    func showContactMenu(){}
}
```
    
</details>
<details>
<summary>After</summary>

- main 파일 

``` swift
var contact = Contact()//생성한 연락처 객체 호출부만 존재
contact.showContactMenu()
```
    
- Contact 파일 : Struct로 구현하였으며 연락처의 메뉴 선택만 가능

```swift
struct Contact {
    var contactManager = ContactManager()
    
    mutating func showContactMenu(){
        var ticket = true
        
        repeat {
            print("\n1) 연락처 추가, 2) 연락처 목록보기, 3) 연락처 검색, X) 종료")
            print("메뉴를 선택하세요 : ")
            
            
            guard let input = readLine(), let selectedMenu = Menu(rawValue: input) else {
                print("선택이 잘못되었습니다 확인 후 다시 입력해주세요")
                continue
            }
            
            switch selectedMenu {
            case .addContact:
                contactManager.addContact()
            case .showContact:
                contactManager.showContactList()
            case .searchContact:
                contactManager.searchContact()
            case .end:
                ticket = false
                print("[프로그램 종료]")
            }
        } while (ticket)
    }
}
    
- ContactManager 파일 : 연락처 추가, 표시, 검색 등 구체적인 기능 수행

```swift
struct ContactManager {
    var contactsArray: [ContactInfo] = []
    
    mutating func addContact() {}
    
    func showContactList(){}
    
    func searchContact(){}
}

```
    
</details>

## ✅ Gray
- 수정 시 고려한 부분


<details>
<summary>Before</summary>
</details>
<details>
<summary>After</summary>
</details>

## ✅ Danny
- 수정 시 고려한 부분


<details>
<summary>Before</summary>
</details>
<details>
<summary>After</summary>
</details>

## ✅ Gama
- 수정 시 고려한 부분


<details>
<summary>Before</summary>
</details>
<details>
<summary>After</summary>
</details>
