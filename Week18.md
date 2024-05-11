## 🍎 냠냠, 실험 1
__: UIBezierPath 를 활용해 햄버거 로고 그리기__

- 코어 그래픽을 활용하면 CPU 를 활용해 그림을 그릴 수 있습니다.
- 오늘은 Core Graphics를 활용해 다음과 같은 햄버거 로고를 만들어보고자 합니다.

<br>

✅ Prism
<details>
<summary>BurgerView with UIBezierPath</summary>

```swift
// BurgerView.swift

final class BurgerView: UIView {
    override func draw(_ rect: CGRect) {
        // MARK: Draw with UIBezierPath
        makeBottomBunPath(rect).stroke()
        makePatty(rect).fill()
        makeLettuce(rect).stroke()
        makeSlicedTomato(rect).stroke()
        makeSirarachaSource(rect).stroke()
        makeTopBun(rect).stroke()
    }
    
    private func makeBottomBunPath(_ rect: CGRect) -> UIBezierPath {
        UIColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0).setStroke()
        let path = UIBezierPath(
            roundedRect: CGRect(
                x: rect.width * 0.1,
                y: rect.height * 0.7625,
                width: rect.width * 0.80,
                height: rect.height * 0.125),
            cornerRadius: 10
        )
        path.lineWidth = 8
        return path
    }
    
    private func makePatty(_ rect: CGRect) -> UIBezierPath {
        UIColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0).setFill()
        let path = UIBezierPath(
            roundedRect: CGRect(
                x: rect.width * 0.075,
                y: rect.height * 0.6125 ,
                width: rect.width * 0.85,
                height: rect.height * 0.1),
            cornerRadius: 15
        )
        return path
    }
    
    private func makeLettuce(_ rect: CGRect) -> UIBezierPath {
        UIColor.green.setStroke()
        let points: [CGPoint] = stride(from: rect.width * 0.1,
                                       through: rect.width * 0.9,
                                       by: (rect.width * 0.8) / 9)
            .map { CGPoint(x: $0, y: rect.height * 0.5575) }
        var controlPoints: [CGPoint] = []
        
        for i in 0..<9 {
            controlPoints.append(
                CGPoint(
                    x: points[i].x + 0.5 * (rect.width * 0.8) / 10,
                    y: i % 2 == 0 ? points[i].y + rect.height * 0.05 : points[i].y - rect.height * 0.05
                )
            )
        }
        
        let path = UIBezierPath()
        path.move(to: points[0])
        for i in 1..<10 {
            path.addQuadCurve(to: points[i], controlPoint: controlPoints[i - 1])
        }
        path.lineWidth = 10
        path.lineCapStyle = .round
        return path
    }
    
    private func makeSlicedTomato(_ rect: CGRect) -> UIBezierPath {
        UIColor.red.setStroke()
        let path = UIBezierPath()
        path.move(to: CGPoint(x: rect.width * 0.125, y: rect.height * 0.4625))
        path.addLine(to: CGPoint(x: rect.width * 0.475, y: rect.height * 0.4625))
        path.move(to: CGPoint(x: rect.width * 0.525, y: rect.height * 0.4625))
        path.addLine(to: CGPoint(x: rect.width * 0.875, y: rect.height * 0.4625))
        path.lineWidth = 15
        return path
    }
    
    private func makeSirarachaSource(_ rect: CGRect) -> UIBezierPath {
        let startPoints: [CGPoint] = stride(from: rect.width * 0.075,
                                            through: rect.width * 0.875,
                                            by: (rect.width * 0.8) / 19)
            .map { CGPoint(x: $0, y: rect.height * 0.3625 ) }
        let endPoints: [CGPoint] = stride(from: rect.width * 0.125,
                                          through: rect.width * 0.925,
                                          by: (rect.width * 0.8) / 19)
            .map { CGPoint(x: $0, y: rect.height * 0.4125) }
        
        UIColor.orange.setStroke()
        let path = UIBezierPath()
        path.lineWidth = 3
        for i in 0..<20 {
            path.move(to: startPoints[i])
            path.addLine(to: endPoints[i])
        }
        return path
    }
    
    private func makeTopBun(_ rect: CGRect) -> UIBezierPath {
        UIColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0).setStroke()
        let path = UIBezierPath()
        path.move(to: CGPoint(x: rect.width * 0.1, y: rect.height * 0.3125))
        path.addQuadCurve(to: CGPoint(x: rect.width * 0.5, y: rect.height * 0.1125),
                          controlPoint: CGPoint(x: rect.width * 0.15, y: rect.height * 0.1125))
        path.addQuadCurve(to: CGPoint(x: rect.width * 0.9, y: rect.height * 0.3125),
                          controlPoint: CGPoint(x: rect.width * 0.85, y: rect.height * 0.1125))
        path.addLine(to: CGPoint(x: rect.width * 0.1, y: rect.height * 0.3125))
        path.lineWidth = 8
        return path
    }
```

</details>
</br>

## 🍌 냠냠, 실험 2
__: UIBezierPath 없이 같은 로고 그리기__

UIBezierPath의 stroke(), fill()공식문서에는 다음과 같은 설명이 있습니다.
```
stroke() - This method automatically saves the current graphics state prior to drawing and restores that state when it is done, so you do not have to save the graphics state yourself.
```

- 위 설명에서 automatically saves the current graphics state 라는 문구는 어떤 의미일까요? graphics state 를 저장하고, 되돌려야하는 이유는 무엇일까요?
- 우리는 이번에 UIBezierPath 없이 위와 같은 로고를 만들어보고자 합니다.
    - 만약 어떤 재료를 그릴 때, 빠뜨린 설정(선 굵기, LineCap 등)이 있다면 어떻게 그려질까요?
        - current graphic context에 파라미터로 존재하는 설정 그대로 그려진다(최근에 설정한 값 그대로)
    - UIBezierPath 를 활용해 그릴 때, 빠뜨린 설정이 있다면 어떻게 그려질까요?
        - UIBezierPath가 current drawing context를 가지고 있기 때문에 기본 설정대로 그려진다
    - 둘은 어떤 차이가 있고 왜 그런 차이가 벌어졌을까요?
        - context를 활용할 경우 이전에 설정한 값들이 context에 남아있게 되어 이전 설정대로 그려지고, UIBezierPath를 활용할 경우 각각의 graphic context를 갖기 때문에 기본 설정대로 그려진다
    - 같은 결과를 만들기 위해서 Graphics State를 저장/복구 하는 방식을 알아봅시다.
        - `CGContextSaveGState`: context의 graphic state stack에 현재의 graphic state를 push해 저장할 수 있다
        - `CGContextRestoreGState`: context의 graphic state stack에서 가장 최근에 저장된 graphic state를 pop해 불러올 수 있다
<br>

✅ Prism
<details>
<summary>BurgerView without UIBezierPath</summary>

```swift
// BurgerView.swift

final class BurgerView: UIView {
    override func draw(_ rect: CGRect) {
        guard let context = UIGraphicsGetCurrentContext() else { return }
        
        // MARK: Draw without UIBezierPath
        drawBottomBun(rect, context: context)
        drawPatty(rect, context: context)
        drawLettuce(rect, context: context)
        drawSlicedTomato(rect, context: context)
        drawSirarachaSource(rect, context: context)
        drawTopBun(rect, context: context)
    }
    
    private func drawBottomBun(_ rect: CGRect, context: CGContext) {
        context.addPath(
            CGPath(
                roundedRect: CGRect(
                    x: rect.width * 0.1,
                    y: rect.height * 0.7625,
                    width: rect.width * 0.80,
                    height: rect.height * 0.125),
                cornerWidth: 10,
                cornerHeight: 10,
                transform: nil
            )
        )
        context.setLineWidth(8)
        context.setStrokeColor(CGColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0))
        context.drawPath(using: .stroke)
    }
    
    private func drawPatty(_ rect: CGRect, context: CGContext) {
        context.addPath(
            CGPath(
                roundedRect: CGRect(
                    x: rect.width * 0.075,
                    y: rect.height * 0.6125 ,
                    width: rect.width * 0.85,
                    height: rect.height * 0.1),
                cornerWidth: 15,
                cornerHeight: 15,
                transform: nil
            )
        )
        context.setFillColor(CGColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0))
        context.drawPath(using: .fill)
    }
    
    private func drawLettuce(_ rect: CGRect, context: CGContext) {
        let points: [CGPoint] = stride(from: rect.width * 0.1,
                                       through: rect.width * 0.9,
                                       by: (rect.width * 0.8) / 9)
            .map { CGPoint(x: $0, y: rect.height * 0.5575) }
        var controlPoints: [CGPoint] = []
        
        for i in 0..<9 {
            controlPoints.append(
                CGPoint(
                    x: points[i].x + 0.5 * (rect.width * 0.8) / 10,
                    y: i % 2 == 0 ? points[i].y + rect.height * 0.05 : points[i].y - rect.height * 0.05
                )
            )
        }
        
        context.move(to: points[0])
        for i in 1..<10 {
            context.addQuadCurve(to: points[i], control: controlPoints[i - 1])
        }
        context.setLineWidth(10)
        context.setLineCap(.round)
        context.setStrokeColor(CGColor(red: 0.0, green: 1.0, blue: 0.0, alpha: 1.0))
        context.drawPath(using: .stroke)
    }
    
    private func drawSlicedTomato(_ rect: CGRect, context: CGContext) {
        context.move(to: CGPoint(x: rect.width * 0.125, y: rect.height * 0.4625))
        context.addLine(to: CGPoint(x: rect.width * 0.475, y: rect.height * 0.4625))
        context.move(to: CGPoint(x: rect.width * 0.525, y: rect.height * 0.4625))
        context.addLine(to: CGPoint(x: rect.width * 0.875, y: rect.height * 0.4625))
        context.setLineWidth(15)
        context.setLineCap(.butt)
        context.setStrokeColor(CGColor(red: 1.0, green: 0.0, blue: 0.0, alpha: 1.0))
        context.drawPath(using: .stroke)
    }
    
    private func drawSirarachaSource(_ rect: CGRect, context: CGContext) {
        let startPoints: [CGPoint] = stride(from: rect.width * 0.075,
                                            through: rect.width * 0.875,
                                            by: (rect.width * 0.8) / 19)
            .map { CGPoint(x: $0, y: rect.height * 0.3625 ) }
        let endPoints: [CGPoint] = stride(from: rect.width * 0.125,
                                          through: rect.width * 0.925,
                                          by: (rect.width * 0.8) / 19)
            .map { CGPoint(x: $0, y: rect.height * 0.4125) }
        
        context.setStrokeColor(CGColor(red: 1.0, green: 117/255, blue: 0.0, alpha: 1.0))
        context.setLineWidth(3)
        for i in 0..<20 {
            context.move(to: startPoints[i])
            context.addLine(to: endPoints[i])
        }
        context.drawPath(using: .stroke)
    }
    
    private func drawTopBun(_ rect: CGRect, context: CGContext) {
        context.move(to: CGPoint(x: rect.width * 0.1, y: rect.height * 0.3125))
        context.addQuadCurve(to: CGPoint(x: rect.width * 0.5, y: rect.height * 0.1125),
                             control: CGPoint(x: rect.width * 0.15, y: rect.height * 0.1125))
        context.addQuadCurve(to: CGPoint(x: rect.width * 0.9, y: rect.height * 0.3125),
                             control: CGPoint(x: rect.width * 0.85, y: rect.height * 0.1125))
        context.addLine(to: CGPoint(x: rect.width * 0.1, y: rect.height * 0.3125))
        context.setLineWidth(8)
        context.setStrokeColor(CGColor(red: 142/255, green: 91/255, blue: 45/255, alpha: 1.0))
        context.drawPath(using: .stroke)
    }
}

```

</details>
</br>

## 📖 참고 자료
[Quartz 2D Programming Guide](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Conceptual/drawingwithquartz2d/dq_paths/dq_paths.html#//apple_ref/doc/uid/TP30001066-CH211-TPXREF101)  
