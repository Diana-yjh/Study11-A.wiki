## 🍎 냠냠, 실험 1
__: Toggle View 구현하기__

- ToggleView의 파일의 View가 어떻게 구성되어있는지를 분석해봅시다.
- stateToggle 을 누를 때 View에는 어떤 변화가 있을까요?
- stateToggle 토글 스위치가 켜져있으면 Text에 State On 이, 토글 스위치가 꺼져있으면 Text에 State Off 가 나타나려면 어떻게 해야할까요?
- State PropertyWrapper는 View에서 어떤 역할을 할까요?
    - 어떤 뷰가 상태에 따라 다르게 보여져야할 때, 어떤 변수를 그 상태를 저장하고 그 상태를 뷰에 자동으로 반영하기 위해 `@State` propertywrapper를 사용한다

<br>

✅ Prism
<details>
<summary>ToggleView 코드</summary>

```swift
// ToggleView.swift

struct ToggleView: View {
    @State private var isStateToggleOn: Bool = false
    
    var body: some View {
        ZStack {
            RoundedRectangle(cornerRadius: 20)
                .stroke(lineWidth: 2)
                .foregroundColor(.red)
            
            VStack {
                Text("State \(isStateToggleOn ? "On" : "Off")")
                
                Toggle("State", isOn: $isStateToggleOn)
                        .padding()
            }
        }
        .padding()
    }
}

```

</details>
</br>

## 🍌 냠냠, 실험 2
__: ToggleView 네 개를 조합해 ContentView 생성__

- ContentView 파일에서 하위 View를 조합해 사진과 같은 UI를 만들어봅시다.
    - ToggleView 2개를 HStackView로 묶고, 그 묶은 StackView를 다시 LazyVStackView로 묶었다.

<br>

✅ Prism
<details>
<summary>ToggleView 네 개를 조합해 만든 ContentView 코드</summary>

```swift
// ContentView.swift

struct ContentView: View {
    let columns = [GridItem(.flexible())]
    
    var body: some View {
        LazyVGrid(columns: columns) {
            HStack {
                ToggleView()
                ToggleView()
            }
            HStack {
                ToggleView()
                ToggleView()
            }
        }
    }
}
```

</details>
</br>

## 🍋 냠냠, 실험 3
__: 여러 뷰가 동시에 관찰하는 Property 생성__
- Model 클래스 내부의 프로퍼티가 바뀌었을 때, 이를 관찰하고 있는 View가 자동적으로 갱신되게 해봅시다.
- ObservedObject, StateObject, EnvironmentObject 중 방법을 선택해서 진행합니다.
    - `@StateObject`와 `@ObservedObject` 사용:
        
        ✅ Prism
        <details>
        <summary>@ObservedObject를 사용한 코드</summary>
        
        ```swift
        // Model.swift

        class DataModel: ObservableObject {
            @Published var isToggleOn: Bool = false
        }
        ```

        ```swift
        // ContentView.swift
        
        struct ContentView: View {
            @StateObject var dataModel = DataModel()
            let columns = [GridItem(.flexible())]
            
            var body: some View {
                LazyVGrid(columns: columns) {
                    HStack {
                        ToggleView(dataModel: dataModel)
                        ToggleView(dataModel: dataModel)
                    }
                    HStack {
                        ToggleView(dataModel: dataModel)
                        ToggleView(dataModel: dataModel)
                    }
                }
            }
        }
        ```

        ```swift
        // ToggleView.swift
        
        struct ToggleView: View {
            @State private var isStateToggleOn: Bool = false
            @ObservedObject var dataModel: DataModel
            
            var body: some View {
                ZStack {
                    RoundedRectangle(cornerRadius: 20)
                        .stroke(lineWidth: 2)
                        .foregroundColor(.red)
                    
                    VStack {
                        Text("State \(isStateToggleOn ? "On" : "Off")")

                        VStack {
                            Toggle("State", isOn: $isStateToggleOn)
                                .padding()
                            Toggle("Environment", isOn: $dataModel.isToggleOn)
                                .padding()
                        }
                    }
                }
                .padding()
            }
        }
        ```

        </details>
        </br>

    <br>

    - `environmentObject(_:)`와 `@EnvironmentObject` 사용:

        ✅ Prism
        <details>
        <summary>@EnvironmentObject를 사용한 코드</summary>
        
        ```swift
        // Model.swift

        class DataModel: ObservableObject {
            @Published var isToggleOn: Bool = false
        }
        ```

        ```swift
        // MyApp.swift
        
        @main
        struct MyApp: App {
            @StateObject var dataModel = DataModel()
            
            var body: some Scene {
                WindowGroup {
                    ContentView()
                        .environmentObject(dataModel)
                }
            }
        }
        ```

        ```swift
        // ContentView.swift
        
        struct ContentView: View {
            let columns = [GridItem(.flexible())]
            
            var body: some View {
                LazyVGrid(columns: columns) {
                    HStack {
                        ToggleView()
                        ToggleView()
                    }
                    HStack {
                        ToggleView()
                        ToggleView()
                    }
                }
            }
        }
        ```

        ```swift
        // ToggleView.swift
        
        struct ToggleView: View {
            @State private var isStateToggleOn: Bool = false
            @EnvironmentObject var dataModel: DataModel
            
            var body: some View {
                ZStack {
                    RoundedRectangle(cornerRadius: 20)
                        .stroke(lineWidth: 2)
                        .foregroundColor(.red)
                    
                    VStack {
                        Text("State \(isStateToggleOn ? "On" : "Off")")

                        VStack {
                            Toggle("State", isOn: $isStateToggleOn)
                                .padding()
                            Toggle("Environment", isOn: $dataModel.isToggleOn)
                                .padding()
                        }
                    }
                }
                .padding()
            }
        }
        ```

        </details>
        </br>

## 📖 참고 자료
[EnvironmentObject](https://developer.apple.com/documentation/swiftui/environmentobject)  
[How to use @EnvironmentObject to share data between views](https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-environmentobject-to-share-data-between-views)  
