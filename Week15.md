## 🍎 냠냠, 실험 1
__: 각 View 역할 이해 및 UserDefault를 활용한 Password의 저장__

- KeyChain은 민감한 개인정보를 관리하기 위해서 애플이 제공하고 있는 기능 중 하나입니다.
- 오늘 우리는 비밀번호를 입력해야만 접근할 수 있는 비밀 일기장 어플을 제작해보면서 KeyChain을 저장하고, 불러오는 과정을 실험해보려 합니다.
- 실험에 앞서, UserDefaults 를 활용해 비밀번호를 먼저 저장해봅시다.
- 이 앱은 총 세 개의 ViewController를 가지며, 각 View의 역할은 다음과 같습니다.

<br>

실험1에서는 두 개의 ViewController를 가지며, 각 View의 역할은 다음과 같습니다.
- 로그인 ViewController
    - 비밀번호를 입력받기 위한 TextField가 있습니다.
    - 총 두 개의 버튼이 위치합니다.
        - `로그인 후 일기장 보기 버튼`: 비밀번호를 검사하여, 일치하면 일기장 ViewController로 화면전환합니다.
        - `새로운 비밀번호 등록 버튼`: UserDefaults를 활용해 비밀번호를 저장하거나, 업데이트합니다.

- 일기장 ViewController
    - 일기 내용을 작성하기 위한 TextField가 있습니다.
    - 총 두 개의 버튼이 위치합니다.
        - 잠금 버튼 : 첫 화면으로 화면전환합니다.
        - 저장 버튼 : 코어데이터에 저장하기 위한 로직을 구현합니다. (추후 CoreData를 학습한 뒤 진행해보세요!)

<br>

✅ Prism
<details>
<summary>UserDefault를 활용한 Password의 저장</summary>

```swift
// KeychainManager.swift

enum KeychainError: Error {
    case noPasword
    case unexpectedPasswordData
    case unhandledError(status: OSStatus)
}

struct KeychainManager {
    static func searchKeychainPassword(id: String) throws -> String {
        let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                    kSecAttrAccount as String: id,
                                    kSecReturnAttributes as String: true,
                                    kSecReturnData as String: true]
        
        var item: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &item)
        
        guard status != errSecItemNotFound else {
            throw KeychainError.noPasword
        }
        
        guard status == errSecSuccess else {
            throw KeychainError.unhandledError(status: status)
        }
        
        guard let item = item as? [String: Any],
              let passwordData = item[kSecValueData as String] as? Data,
              let password = String(data: passwordData, encoding: .utf8) else {
            throw KeychainError.unexpectedPasswordData
        }
        
        return password
    }
    
    static func addKeychainPassword(id: String, password: String) {
        let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                    kSecAttrAccount as String: id,
                                    kSecValueData as String: password.data(using: .utf8)!]
        
        let status = SecItemAdd(query as CFDictionary, nil)
        
        guard status == errSecSuccess else {
            return
        }
    }
}
```

</details>
</br>

✅ Gray
<details>
<summary>UserDefault를 활용한 Password의 저장</summary>

```swift

```

</details>
</br>

## 🍌 냠냠, 실험 2
__: KeyChain을 활용해 비밀번호를 저장하고, 검증하기__

- KeyChain을 통해 정보를 저장하기 위해서 우리는 저장하고자하는 Data와 Attribute, 그리고 KeyChainItem의 관계를 이해해야합니다.
- 우리는 오늘 일기장에 접근하기 위한 비밀번호를 KeyChain을 통해 저장하고, 저장된 비밀번호를 불러오고, 새로운 비밀번호로 업데이트하는 과정을 거쳐보고자 합니다.

<br>

KeyChain에 Data를 저장하기 위해 필요한 요소에는 무엇이 있는지 확인해봅시다.
- Data, Attribute, KeychainItem은 서로 어떤 관계일까요?
- 우리가 메인 화면에서 비밀번호를 만들어, Data로 저장하고 싶다면, 어떤 과정을 거쳐야 할까요?
    - kSecClass 로는 kSecClassGenericPassword 를 활용합니다.
    - 필요한 KeychainItem의 각 Attribute가 어떤 의미를 가지는지 이해해봅시다.
- 메인 화면에서 ‘새로운 비밀번호 등록’ 버튼을 눌러, 키체인에 원하는 값을 저장해봅시다.

<br>

KeyChain에 저장된 Data를 꺼내오는 방법을 확인해봅시다.
- SecItemCopyMatching 메서드의 두 매개변수를 확인해봅시다.
    - query는 무엇에 활용될까요?
    - query 를 구성하는 요소들에는 무엇이 있을까요?
    - result는 무엇에 활용될까요?
- 꺼내온 값에서 우리가 원하는 데이터(비밀번호)를 추출해봅시다.

<br>

메인 화면에서 새로 작성한 비밀번호가 KeyChain 속 비밀번호와 같은지 대조하고, 만약 같다면 일기장 ViewController를 보여줍니다.

<br>

✅ Prism
<details>
<summary>KeyChain을 활용한 비밀번호를 저장 및 검증</summary>

```swift
// KeychainManager.swift

enum KeychainError: Error {
    case noPasword
    case unexpectedPasswordData
    case unhandledError(status: OSStatus)
}

struct KeychainManager {
    static func searchKeychainPassword(id: String) throws -> String {
        let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                    kSecAttrAccount as String: id,
                                    kSecReturnAttributes as String: true,
                                    kSecReturnData as String: true]
        
        var item: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &item)
        
        guard status != errSecItemNotFound else {
            throw KeychainError.noPasword
        }
        
        guard status == errSecSuccess else {
            throw KeychainError.unhandledError(status: status)
        }
        
        guard let item = item as? [String: Any],
              let passwordData = item[kSecValueData as String] as? Data,
              let password = String(data: passwordData, encoding: .utf8) else {
            throw KeychainError.unexpectedPasswordData
        }
        
        return password
    }
    
    static func addKeychainPassword(id: String, password: String) {
        let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                    kSecAttrAccount as String: id,
                                    kSecValueData as String: password.data(using: .utf8)!]
        
        let status = SecItemAdd(query as CFDictionary, nil)
        
        guard status == errSecSuccess else {
            return
        }
    }
}
```

</details>
</br>

✅ Gray
<details>
<summary>KeyChain을 활용한 비밀번호를 저장 및 검증</summary>

```swift
// LoginViewController.swift
func registPassword() throws {
    let account = credentials?.username
    let password = credentials?.password.data(using: String.Encoding.utf8)
    let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                kSecAttrAccount as String: account!,
                                kSecValueData as String: password!]
    let status = SecItemAdd(query as CFDictionary, nil)
    guard status == errSecSuccess else { throw KeyChainError.unhandledError }
    
}

func checkPassword() throws -> String {
    let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                kSecMatchLimit as String: kSecMatchLimitOne,
                                kSecReturnAttributes as String: true,
                                kSecReturnData as String: true]
    
    var item: CFTypeRef?
    let status = SecItemCopyMatching(query as CFDictionary, &item)
    guard status != errSecItemNotFound else { throw KeyChainError.noPassword }
    guard status == errSecSuccess else { throw KeyChainError.unhandledError }
    
    guard let existingItem = item as? [String : Any],
          let passwordData = existingItem[kSecValueData as String] as? Data,
    let password = String(data: passwordData, encoding: String.Encoding.utf8) else {
        throw KeyChainError.unhandledError
    }
    
    return password
}
```

</details>
</br>

## 🍋 냠냠, 실험 3
__: 비밀번호를 대조하여 새로운 비밀번호로 업데이트 하기__
- KeyChain을 활용해 비밀번호를 저장하고, 불러오기까지 해봤다면, 이제 마지막으로 업데이트를 진행해볼 차례입니다.
- 본래 KeyChainItem은 기존의 비밀번호를 알지 못하더라도, 값의 Update가 가능합니다. 하지만 우리는 현재 KeyChain의 정보를 곧바로 비밀 번호로 사용하고 있기 때문에, 기존의 비밀번호를 확인한 후 새로운 비밀번호로 업데이트를 진행하고자 합니다.

<br>

비밀번호 변경 화면으로 이동합니다.<br>
기존 비밀번호와 새로운 비밀번호를 입력한 후, ‘비밀번호 변경하기’ 버튼을 누릅니다.
- KeyChain에서 기존의 비밀번호를 불러와 기존의 비밀번호와 대조합니다.
- 만약 일치하는 경우, 새로운 비밀번호를 KeyChain에 업데이트합니다.

<br>

✅ Prism
<details>
<summary>KeyChain을 활용한 비밀번호를 저장 및 검증</summary>

```swift
// KeychainManager.swift

struct KeychainManager {
    ...
    
    static func updateKeychainPassword(id: String, password: String) {
        let query: [String: Any] = [kSecClass as String: kSecClassGenericPassword,
                                    kSecAttrAccount as String: id]
        
        let attributes: [String: Any] = [kSecAttrAccount as String: id,
                                         kSecValueData as String: password.data(using: .utf8)!]
        
        let status = SecItemUpdate(query as CFDictionary, attributes as CFDictionary)
        
        guard status == errSecSuccess else {
            return
        }
    }
}
```

</details>
</br>

✅ Gray
<details>
<summary>KeyChain을 활용한 비밀번호를 저장 및 검증</summary>

```swift
//passwordViewController
func updateItemOnKeyChain(password: String) {
    let previousQuery: [String: Any] = [kSecClass as String: kSecClassGenericPassword]
    
    let newPassword = password.data(using: .utf8)
    let updateQuery: [String: Any] = [kSecValueData as String: newPassword!]
    let status = SecItemUpdate(previousQuery as CFDictionary, updateQuery as CFDictionary)
    
    guard status == errSecSuccess else {
        return
    }
}
```

</details>
</br>

## 📖 참고 자료
[Adding a password to the keychain](https://developer.apple.com/documentation/security/keychain_services/keychain_items/adding_a_password_to_the_keychain)  
[Searching for keychain items](https://developer.apple.com/documentation/security/keychain_services/keychain_items/searching_for_keychain_items)  
[Updating and deleting keychain items](https://developer.apple.com/documentation/security/keychain_services/keychain_items/updating_and_deleting_keychain_items)  
