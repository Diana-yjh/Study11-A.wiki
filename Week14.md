## 🍎 냠냠, 실험 1
__: NSCache__

- 같은 데이터를 반복적으로 요청하여 처리하는 것은 매우 비효율적인 일이지요. 우리는 자주 사용하는 데이터를 캐시 데이터로 저장하여 효율적으로 일을 처리하는 프로그램을 만들 수 있습니다.
- NSCache를 이용하면 key-value의 형태로 손쉽게 캐싱을 구현할 수 있는데요, 실험 1에서는 NSCache를 활용하여 아래와 같은 앱을 만들어보려합니다.

이미지 1: https://wallpaperaccess.com/download/europe-4k-1369012<br>
이미지 2: https://wallpaperaccess.com/download/europe-4k-1318341<br>

각 UI요소들의 역할은 아래와 같습니다.
- ImageView(2개): 받아온 이미지를 표시합니다.
- 이미지 받아오기(2개): URLSession을 통해 이미지 URL로부터 이미지를 받아와 ImageView에 표시합니다. 만약 캐시된 데이터가 있다면 캐시된 데이터를 활용합니다.
    - 캐시 데이터가 없을 경우: 이미지를 요청한 후, “새로운 이미지를 받아왔습니다" 출력
    - 캐시 데이터가 있을 경우: 캐시된 데이터를 활용한 후, “캐시된 데이터가 있습니다.” 출력
- 이미지 초기화: ImageView의 image를 nil로 만들어줍니다.
- 캐시 비우기: 저장된 캐시를 모두 제거합니다.

각 UI요소들이 의도대로 동작하도록 NSCache를 이용하여 구현합니다.

✅ Prism
<details>
<summary>In-Memory Chaching using NSCache</summary>

```swift
//
//  ViewController.swift
//  CacheExamples
//
//  Created by Jaehun Lee on 4/13/24.
//

import UIKit

class ViewController: UIViewController {
    let cache = NSCache<NSString, UIImage>()
    
    @IBOutlet var firstImageView: UIImageView!
    @IBOutlet var secondImageView: UIImageView!
    
    @IBAction func loadFirstImage(_ sender: UIButton) {
        let url = URL(string: "https://wallpaperaccess.com/download/europe-4k-1369012")!
        
        loadImage(from: url, to: firstImageView)
    }
    
    @IBAction func loadSecondImage(_ sender: UIButton) {
        let url = URL(string: "https://wallpaperaccess.com/download/europe-4k-1318341")!
        
        loadImage(from: url, to: secondImageView)
    }
    
    func loadImage(from url: URL, to imageView: UIImageView) {
        if let image = cache.object(forKey: NSString(string: url.absoluteString)) {
            imageView.image = image
        } else {
            URLSession.shared.dataTask(with: url) { data, _, _ in
                if let data,
                   let image = UIImage(data: data) {
                    self.cache.setObject(image, forKey: NSString(string: url.absoluteString))
                    
                    DispatchQueue.main.async {
                        imageView.image = image
                    }
                }
            }.resume()
        }
    }
    
    @IBAction func removeImages() {
        firstImageView.image = nil
        secondImageView.image = nil
    }
    
    @IBAction func removeCache() {
        cache.removeAllObjects()
    }

    override func viewDidLoad() {
        super.viewDidLoad()
    }
}

```

</details>
</br>

## 🍌 냠냠, 실험 2
__: URLCache__

Swift에서 Cache를 하기위해 제공하는 객체에는 NSCache와 URLCache가 있습니다. 이 둘은 어떤 차이점이 있을까요?
이번에는 실험 1에서 구현했던 앱을 URLCache를 이용하여 구현해보도록 합시다.

- 요구사항은 실험 1과 같습니다.
- NSCache로 구현했던 코드를 URLCache로 변경해봅니다.
- 팀원과 NSCache와 URLCache는 어떻게 달랐는지 이야기를 나누어봅시다.
    - NSCache와 URLCache의 차이점은 무엇인가요?
        - NSCache: 원하는 데이터 Key-Value 쌍을 캐싱함
        - URLCache: Request에 대한 Response를 캐싱함
    - 메모리 캐싱과 디스크 캐싱의 차이는 무엇이고, 어떤 장단점이 있을까요?
        - In-memory Caching: 비교적 빠르다. 앱 종료 시 캐싱한 데이터는 날아간다.
        - On-disk Caching: 비교적 느리다. 앱이 종료되어도 캐싱한 데이터가 남아있다.
- 캐시를 구현할 때 고려해야하는 캐시 운용 정책에는 어떤 것들이 있을까요?

✅ Prism
<details>
<summary>Caching response using URLCache</summary>

```swift
//
//  ViewController.swift
//  CacheExamples
//
//  Created by Jaehun Lee on 4/13/24.
//

import UIKit

class ViewController: UIViewController {
    @IBOutlet var firstImageView: UIImageView!
    @IBOutlet var secondImageView: UIImageView!
    
    @IBAction func loadFirstImage(_ sender: UIButton) {
        let url = URL(string: "https://wallpaperaccess.com/download/europe-4k-1369012")!
        
        loadImage(from: url, to: firstImageView)
    }
    
    @IBAction func loadSecondImage(_ sender: UIButton) {
        let url = URL(string: "https://wallpaperaccess.com/download/europe-4k-1318341")!
        
        loadImage(from: url, to: secondImageView)
    }
    
    func loadImage(from url: URL, to imageView: UIImageView) {
        let request = URLRequest(url: url)
        
        if let cachedResponse = URLCache.shared.cachedResponse(for: request) {
            imageView.image = UIImage(data: cachedResponse.data)
        } else {
            URLSession.shared.dataTask(with: url) { data, response, _ in
                if let data, let response,
                   let image = UIImage(data: data) {
                    let cachedResponse = CachedURLResponse(response: response, data: data)
                    URLCache.shared.storeCachedResponse(cachedResponse, for: request)
                    
                    DispatchQueue.main.async {
                        imageView.image = image
                    }
                }
            }.resume()
        }
    }
    
    @IBAction func removeImages() {
        firstImageView.image = nil
        secondImageView.image = nil
    }
    
    @IBAction func removeCache() {
        URLCache.shared.removeAllCachedResponses()
    }

    override func viewDidLoad() {
        super.viewDidLoad()
    }
}

```

</details>
</br>

## 🍋 냠냠, 더 알아보기
__: URLRequest의 캐시 정책__
- URLRequest에도 캐시 정책을 설정할 수 있으며, 그 정책에 따라 캐싱을 자동으로 하게됩니다. 그렇다면 URLRequest는 기본적으로 어떤 캐시 정책을 가지고 있을까요?
    - default policy는 `.useProtocolCachePolicy`이다
    - HTTP Caching 동작 방식
        - 1. request에 대한 캐시된 response가 없을 경우, URL loading system이 원본 소스로부터 데이터를 불러온다.
        - 2. 캐시된 response가 있고, 반드시 매번 재검증되어야 하는 response가 아니거나 만료 기간을 넘긴 것이 아니라면 URL loading system이 캐시된 response를 반환한다.
        - 3. 반드시 매번 재검증되어야 하는 response이거나 만료 기간을 넘겼다면, URL loading system은 리소스에 변화가 있는지를 확인하기 위해 원본 소스에 HEAD request를 보낸다. 변화가 있다면 원본 소스로부터 데이터를 불러오고, 그렇지 않다면 캐시된 response를 반환한다.

<img src="https://docs-assets.developer.apple.com/published/d4a7d0cbf4/46788d50-fb95-48f2-8360-b8c2a4bf1648.png" width=700><br>


- 그런데 위의 실험에서 제시한 이미지 URL을 URLRequest에 담아서 요청을 할 경우, 이미지가 자동으로 캐싱이 되지 않는 것을 확인할 수 있습니다. 그 이유는 무엇일까요?
    - request에 대한 response만 캐싱했을 뿐, 이미지에 대해서는 캐싱하지 않았기 때문이다.
    - raw data를 UIImage로 매번 변환하는데 드는 비용을 줄이고 싶다면, 변환이 완료된 UIImage를 캐싱하면 된다.

## 📖 참고 자료
[HTTP caching behavior](https://developer.apple.com/documentation/foundation/nsurlrequest/cachepolicy/useprotocolcachepolicy#2994181)  
[How to cache data using NSCache](https://www.hackingwithswift.com/example-code/system/how-to-cache-data-using-nscache)  
[Image Caching with URLCache](https://levelup.gitconnected.com/image-caching-with-urlcache-4eca5afb543a)  
