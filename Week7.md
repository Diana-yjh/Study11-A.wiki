## 🍎 냠냠 실험 1
### 고차함수
- `map` : 기존의 컨테이너를 변형시켜서 새로운 컨테이너로 대응시킨다. 새로운 컨테이너를 생성.
- `filter` : 기존 컨테이너에 있는 요소 중에서 조건에 맞는 것들만 걸러서 새로운 컨테이너에 저장한다.
- `reduce` : 기존 컨테이너의 요소들을 결합한 결과를 반환시킨다.

### 고차함수 직접 만들기 (map, filter, reduce)

```swift
extension Array {
    func myMap<T>(_ transform: (Element) -> T) -> [T] {
        var resultArr: [T] = []
        
        for item in self {
            resultArr.append(transform(item))
        }
        return resultArr
    }
    
    func myReduce(_ initialResult: Element, _ nextPartialResult: (Element, Element) -> Element) -> Element {
        var result = initialResult
        
        for item in self {
            result = nextPartialResult(result, item)
        }
        return result
    }
    
    func myFilter(_ isIncluded: (Element) -> Bool) -> [Element] {
        var resultArr: [Element] = []
        
        for item in self {
            if isIncluded(item) {
                resultArr.append(item)
            }
        }
        return resultArr
    }
}
```
### 그 외의 고차함수
- `sort` : 컨테이너의 요소들을 비교하여 정렬된 컨테이너를 반환해줍니다. Self가 반드시 RandomAccessCollection을 만족시켜야 합니다.
- `sorted` : 원본 배열을 정렬하여 다시 반환해주는 sort와 달리 원본배열의 복사본을 만들어 반환해줍니다.
- `compactMap` : map과 기능은 비슷하나 nil을 제외한 Optional이 아닌 값을 반환해줍니다.
- `flatMap` : 중첩 배열을 flat한 배열로 변환시켜 nil이 아닌 값을 반환해줍니다.

### 고차함수 사용시 장점
- 고차함수를 사용했을 때 코드가 간결해지고 적절히 사용했을 때는 가독성이 향상될 수 있다.
- 상수에 바로 대입할 수 있기 때문에 불변성을 보장할 수 있다.