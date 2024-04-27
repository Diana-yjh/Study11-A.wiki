## 🍎 냠냠, 실험 1
__: async/await로 간단한 프로젝트 리팩터링하기__

- 우리는 지금까지 GCD (혹은 Operation)을 활용하여 비동기 프로그래밍을 구현해왔습니다.
- 기존의 GCD만해도 강력한 기능을 제공했지만 사용하는데에 까다로운 점, 단점이 존재하기도 했습니다.
- 실험 1에서는 간단한 프로젝트에서 구현된 비동기 코드를 async/await로 리팩터링해보는 시간을 가져봅시다.

<br>

RandomImageDownLoader 는 URLSession을 활용하여 이미지를 다운로드하는 타입으로, completionHandler를 활용하고 있습니다.
기존에 작성된 프로젝트에서 비동기로 동작하고 있는 코드들을 async와 await를 활용하여 리팩터링해보고 코드가 어떻게 변화하는지 확인해봅시다.
- 에러를 처리하기 위한 방법에는 어떠한 것들이 있을까요?
    - async 메서드에서 error를 throw하도록하고 메서드를 호출하는 곳에서 try...catch문으로 예외처리를 해줄 수 있다

<br>

✅ Prism
<details>
<summary>Completion Handler를 사용한 코드 리팩토링</summary>

```swift
// ViewController.swift

class ViewController: UIViewController {
    @IBOutlet weak var imageView: UIImageView!
    @IBOutlet weak var downloadLabel: UILabel!
    
    let downloader = RandomImageDownLoader()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        imageView.backgroundColor = .lightGray
    }

    @IBAction func downloadImageButton(_ sender: UIButton) {
        self.downloadLabel.text = "이미지를 다운로드 중입니다..."
        
        Task {
            do {
                let image = try await downloader.download()
                
                imageView.image = image
                downloadLabel.text = "다운로드 완료!"
            } catch ImageDownloadError.someError {
                downloadLabel.text = "이미지 다운로드에 실패했습니다 ㅜ"
                print("Error occured while download image")
            } catch {
                downloadLabel.text = "알 수 없는 오류가 발생했습니다"
                print("Unknown error occured")
            }
        }
    }
}
```

```swift
// RandomImageDownloader.swift

struct RandomImageDownLoader {
    let randomImageDownLoadUrl = URL(string: "https://source.unsplash.com/random/240x240")!
    
    func download() async throws -> UIImage {
        guard let (data, _) = try? await URLSession.shared.data(for: URLRequest(url: randomImageDownLoadUrl)),
              let image = UIImage(data: data) else {
            throw ImageDownloadError.someError
        }
        
        return image
    }
}
```

</details>
</br>

## 🍌 냠냠, 실험 2
__: 기존 프로젝트 리팩토링하기__

- async와 await를 사용해보니 어땠나요? 코드가 어떻게 변화했고, 어떤 장단점이 있었나요?
- 실험 2에서는 진행했던 프로젝트들을 async와 await를 활용하여 리팩터링해봅시다 🙂

<br>

캠프에서 진행했던 오픈마켓, 은행 창구 매니저 등 비동기 프로그래밍이 구현된 프로젝트를 준비합니다.
준비한 프로젝트에 새로운 브랜치를 생성하여 리팩터링을 진행합니다.

<br>

✅ Prism

[Code Change](https://github.com/PrismSpirit/ios-box-office/commit/eefe6c0195ffc613e3c9ea7193b143d2d4ba2259)

</br>

## 📖 참고 자료
[data(for:delegate:)](https://developer.apple.com/documentation/foundation/urlsession/3767352-data)  
