## 🍎 냠냠, 실험 1
테이블 뷰와 커스텀 셀 만들기</br>

✅ Prism
<details>
<summary>Before</summary>

```swift
enum FoodType: String {
    case American
    case Chinese
    case Korean
    case Japanese
    
    var name: String {
        return self.rawValue
    }
}

struct Food {
    let name: String
    var price: Int
}

class ViewController: UIViewController {
    @IBOutlet var tableView: UITableView!
    
    var menu: [FoodType: [Food]] = [
        .American: [
            Food(name: "햄버거", price: 5000),
            Food(name: "피자", price: 18000),
            Food(name: "아메리카노", price: 41000)
        ],
        .Chinese: [
            Food(name: "탕수육", price: 18000)
        ],
        .Korean: [
            Food(name: "비빔밥", price: 8000),
            Food(name: "돼지갈비", price: 20000)
        ],
        .Japanese: [
            Food(name: "스시", price: 20000),
            Food(name: "스윙스(돈까스)", price: 5000)
        ]
    ]
    
    var menuTuple: [(FoodType, [Food])] = []
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        self.menuTuple = menu.map { ($0.key, $0.value) }.sorted { $0.0.rawValue < $1.0.rawValue }

        tableView.dataSource = self
        tableView.delegate = self
        
        tableView.allowsMultipleSelection = true
    }
}

extension ViewController: UITableViewDataSource {
    func numberOfSections(in tableView: UITableView) -> Int {
        return menuTuple.count
    }
    
    func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
        return menuTuple[section].0.name
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return menuTuple[section].1.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: "CustomTableViewCell", for: indexPath) as? CustomTableViewCell else {
            return UITableViewCell()
        }
        
        cell.selectionStyle = .none
        
        cell.cellLabel.text = menuTuple[indexPath.section].1[indexPath.item].name
        
        return cell
    }
}
```
</details>
</br>

✅ Diana
<details>
<summary>Before</summary>

```swift
enum FoodType: String, CaseIterable {
    case American
    case Chinese
    case Korean
    case Japanese
    
    var type: String {
        switch self {
        case .American:
            return "American"
        case .Chinese:
            return "Chinese"
        case .Korean:
            return "Korean"
        case .Japanese:
            return "Japanese"
        }
    }
}

struct Food {
    let name: String
    var price: Int
}

class ViewController: UIViewController {
    @IBOutlet var tableView: UITableView!
    
    var menu: [FoodType: [Food]] = [
        .American: [
            Food(name: "햄버거", price: 5000),
            Food(name: "피자", price: 18000),
            Food(name: "아메리카노", price: 41000)
        ],
        .Chinese: [
            Food(name: "탕수육", price: 18000)
        ],
        .Korean: [
            Food(name: "비빔밥", price: 8000),
            Food(name: "돼지갈비", price: 20000)
        ],
        .Japanese: [
            Food(name: "스시", price: 20000),
            Food(name: "스윙스(돈까스)", price: 5000)
        ]
    ]
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        tableView.delegate = self
        tableView.dataSource = self
    }
}

extension ViewController: UITableViewDelegate, UITableViewDataSource {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        
        let foodType = FoodType.allCases[section]
        let menu = menu[foodType] ?? []
        
        return menu.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: "CustomTableViewCell") as? CustomTableViewCell else {
            return UITableViewCell()
        }
        
        let foodType = FoodType.allCases[indexPath.section]
        let menuName = menu[foodType]?[indexPath.row]
        
        cell.menuLabel.text = menuName?.name
        
        return cell
    }
    
    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        return 50
    }
    
    func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
        return FoodType.allCases[section].type
    }
    
    func numberOfSections(in tableView: UITableView) -> Int {
        return FoodType.allCases.count
    }
}

```
</details>
</br>

✅ Danny
<details>
<summary>Before</summary>

```swift
import UIKit

class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
    
    @IBOutlet weak var tableView: UITableView!
    
    let cellIdentifier: String = "cell"
    
    var americanFood: [String] = ["햄버거", "피자", "아메리카노"]
    var chineseFood: [String] = ["탕수육"]
    var koreanFood: [String] = ["비빔밥", "돼지갈비"]
    var japaneseFood: [String] = ["스시", "스윙스(돈까스)"]
    
    var circleImageView = UIImage(systemName: "circle")
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    
    func numberOfSections(in tableView: UITableView) -> Int {
        return 4
    }
    
    func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
        switch section {
        case 0:
            return "American"
        case 1:
            return "Chinese"
        case 2:
            return "Korean"
        case 3:
            return "Japanese"
        default:
            return ""
        }
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        switch section {
        case 0:
            return americanFood.count
        case 1:
            return chineseFood.count
        case 2:
            return koreanFood.count
        case 3:
            return japaneseFood.count
        default:
            return 0
        }
    }
    
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell: CustomTableViewCell = tableView.dequeueReusableCell(withIdentifier: self.cellIdentifier, for: indexPath) as! CustomTableViewCell
        
        cell.imageView?.image = circleImageView
        
        if indexPath.section == 0 {
            cell.dataLabel?.text = americanFood[Int(indexPath.row)]
        } else if indexPath.section == 1 {
            cell.dataLabel?.text = chineseFood[Int(indexPath.row)]
        } else if indexPath.section == 2 {
            cell.dataLabel?.text = koreanFood[Int(indexPath.row)]
        } else if indexPath.section == 3 {
            cell.dataLabel?.text = japaneseFood[Int(indexPath.row)]
        }

        return cell
    }
    
}
```

</details>
</br>

## 🔍 고민했던 부분
### 1. setSelected(_:animated:)
cell의 select 상태를 관리해서 각 상태마다 cell에 변화를 줄 수 있다.
선택된 cell은 기본적으로 회색의 backgroundView를 가지게 됨
</br>
### 2. cell.selectionStyle
선택된 cell의 회색 background를 투명으로 지정해주기 위해서 cell.selectionStyle = .none 가능.
</br>
### 3. titleForHeaderInSection / titleForFooterInSection
테이블의 섹션 이름을 반환하는 메소드
각각 cell의 상단, 하단에 section을 추가하여 title을 지정할 수 있음
