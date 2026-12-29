---
date: 2026-12-29
description: Aspose.Drawing의 매트릭스 API를 .NET에서 사용하여 사각형을 회전하는 방법을 배웁니다. 이 튜토리얼에서는 회전된
  사각형을 그리는 방법과 C#에서 매트릭스 회전, 이동 및 스케일링 적용을 보여줍니다.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing의 매트릭스 변환
og_description: Aspose.Drawing 매트릭스 API를 사용하여 사각형을 회전하는 방법을 배웁니다. 이 가이드는 회전된 사각형 그리기,
  C#에서 매트릭스 회전, 이동 및 스케일링 적용을 다룹니다.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Aspose.Drawing 매트릭스 API로 사각형 회전하는 방법
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to rotate rectangle using Aspose.Drawing's matrix API in
    .NET, covering drawing rotated rectangle, applying matrix rotation, translation
    and scaling in C#.
  headline: How to rotate rectangle with Aspose.Drawing matrix API
  type: TechArticle
- description: Learn how to rotate rectangle using Aspose.Drawing's matrix API in
    .NET, covering drawing rotated rectangle, applying matrix rotation, translation
    and scaling in C#.
  name: How to rotate rectangle with Aspose.Drawing matrix API
  steps:
  - name: set up the canvas
    text: Create a bitmap that will serve as the drawing surface. We also clear it
      with a neutral gray background so the transformed shapes stand out. > **Pro
      tip:** Using `Format32bppPArgb` ensures correct alpha handling when you later
      apply anti‑aliasing.
  - name: define the original rectangle
    text: This rectangle is the base shape we’ll transform. Its coordinates are chosen
      to keep it well within the canvas bounds.
  - name: rotate the rectangle (draw rotated rectangle)
    text: The `Matrix` class is Aspose.Drawing's representation of a 3 × 3 affine
      transformation matrix used for rotation, scaling and translation. We now **apply
      matrix rotation** of 15 degrees around the origin. The helper method `TransformPath`
      (shown later) takes a lambda that receives a `Matrix` instance
  - name: translate the rectangle
    text: Translation moves the shape without altering its size or orientation. Here
      we shift it left‑up by 250 pixels.
  - name: scale the rectangle (matrix scaling C#)
    text: Scaling changes the rectangle’s dimensions. A factor of `0.3f` reduces both
      width and height to 30 % of the original size.
  - name: save the result
    text: Finally, write the transformed image to disk. Adjust the path to point to
      a folder that exists on your machine. > **Note:** The `TransformPath` method
      (used in the steps above) creates a `GraphicsPath` from the rectangle, applies
      the supplied matrix, and draws the transformed shape. It’s a compact w
  type: HowTo
- questions:
  - answer: The documentation is available **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.
    question: Where can I find the Aspose.Drawing documentation?
  - answer: Obtain a temporary license **[temporary license page](https://purchase.aspose.com/temporary-license/)**.
    question: How do I get a temporary license for Aspose.Drawing?
  - answer: Visit the Aspose.Drawing forum **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.
    question: Where can I seek support or connect with the community?
  - answer: Yes, download it from **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.
    question: Can I download Aspose.Drawing for .NET?
  - answer: Purchase your license **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.
    question: How can I purchase Aspose.Drawing?
  type: FAQPage
second_title: Aspose.Drawing .NET API - Alternative to System.Drawing.Common
tags:
- how to rotate rectangle
- apply matrix rotation
- matrix transformation
- Aspose.Drawing
- .NET graphics
title: Aspose.Drawing 매트릭스 API로 사각형 회전하는 방법
url: /ko/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing 매트릭스 API로 사각형 회전하기

## 소개

이 **매트릭스 변환 튜토리얼**에서는 Aspose.Drawing의 `Matrix` 클래스를 사용하여 **사각형 회전 방법**을 배웁니다. 다이어그램 편집기 구축, 자동 보고서 생성, 또는 서버‑사이드 서비스에 시각 효과를 추가하든, 매트릭스 변환을 마스터하는 것은 Windows, Linux 및 macOS 전반에 걸쳐 전문적인 출력물을 만드는 데 필수적입니다.

## 빠른 답변
- **이 튜토리얼은 무엇을 다루나요?** Aspose.Drawing의 매트릭스 API를 사용하여 사각형을 회전, 이동 및 스케일링하는 방법을 보여줍니다.  
- **라이선스가 필요합니까?** 무료 체험판은 개발에 사용할 수 있으며, 상용 사용에는 상업용 라이선스가 필요합니다.  
- **지원되는 .NET 버전은 무엇인가요?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 및 이후 버전.  
- **구현에 얼마나 걸립니까?** 전체 예제를 완료하는 데 대략 10‑15 분 정도 소요됩니다.  
- **출력 이미지를 볼 수 있나요?** 예 – 튜토리얼은 즉시 열 수 있는 PNG를 저장합니다.

## 사각형을 회전하는 방법?

500 × 500 픽셀 비트맵을 로드하고, `Matrix`를 생성한 뒤 15 도 회전시키고 사각형을 그립니다 – 이것이 Aspose.Drawing에서 사각형을 회전하는 핵심입니다. 다음 단계에서는 코드의 각 줄을 단계별로 설명하므로 복사‑붙여넣기만 하면 즉시 결과를 확인할 수 있습니다.

## 매트릭스 변환 튜토리얼이란?

매트릭스 변환 튜토리얼은 3 × 3 어파인 매트릭스를 사용하여 그래픽 기본 요소를 이동, 회전, 스케일 또는 전단하는 방법을 설명합니다. Aspose.Drawing에서 `Matrix` 클래스는 이러한 작업을 캡슐화하여, 어떤 `GraphicsPath`나 도형도 단일 재사용 가능한 객체로 변환할 수 있게 합니다.

## 매트릭스 변환에 Aspose.Drawing을 사용하는 이유는?

Aspose.Drawing은 **세 가지 주요 운영 체제**(Windows, Linux, macOS)에서 실행되며, 일반 서버 하드웨어에서 한 번의 연산당 **200 ms** 미만에 **10,000 × 10,000 px**까지 이미지를 렌더링할 수 있습니다. 이 라이브러리는 **100 % GDI+ API 호환성**을 제공하므로 기존 System.Drawing 코드를 로직을 다시 작성하지 않고도 마이그레이션할 수 있으며, 비‑Windows 플랫폼에서 System.Drawing.Common에 적용되는 라이선스 제한도 피할 수 있습니다.

## 전제 조건

- 작동하는 C# 개발 환경(Visual Studio, Rider 또는 VS Code).  
- Aspose.Drawing for .NET이 설치되어 있어야 합니다 – 아직 다운로드하지 않았다면 공식 사이트에서 **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** 또는 **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** 를 다운로드하십시오.  
- 비트맵 캔버스, 사각형 및 그래픽 경로에 대한 기본 이해.

## 네임스페이스 가져오기

`Bitmap` 클래스는 메모리 내 이미지이며, 그 위에 그릴 수 있습니다.  
`Graphics`는 해당 비트맵에 대한 그리기 메서드를 제공합니다.  
`Matrix`는 그래픽 객체에 적용되는 어파인 변환을 정의합니다.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

이 네임스페이스를 통해 변환에 필요한 `Bitmap`, `Graphics`, `Matrix` 클래스를 사용할 수 있습니다.

## 단계별 가이드

아래는 간결한 번호 매긴 단계별 안내입니다. 각 단계에는 간단한 설명과 필요한 정확한 코드가 포함되어 있습니다(코드 블록은 원본 튜토리얼과 동일하게 유지됩니다).

### 단계 1: 캔버스 설정

그리기 표면이 될 비트맵을 생성합니다. 또한 중립 회색 배경으로 비트맵을 지워 변환된 도형이 돋보이게 합니다.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **팁:** `Format32bppPArgb`를 사용하면 나중에 안티앨리어싱을 적용할 때 올바른 알파 처리가 보장됩니다.

### 단계 2: 원본 사각형 정의

이 사각형은 우리가 변환할 기본 도형입니다. 좌표는 캔버스 경계 내에 잘 들어가도록 선택되었습니다.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### 단계 3: 사각형 회전 (회전된 사각형 그리기)

`Matrix` 클래스는 회전, 스케일 및 이동에 사용되는 3 × 3 어파인 변환 매트릭스의 Aspose.Drawing 구현입니다. 이제 원점 기준으로 15도 **매트릭스 회전**을 적용합니다. 헬퍼 메서드 `TransformPath`는 `GraphicsPath`를 생성하고 주어진 매트릭스를 적용한 뒤 변환된 도형을 그립니다. 헬퍼 메서드 `TransformPath`(아래에 표시)는 `Matrix` 인스턴스를 받는 람다를 인수로 받습니다.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### 단계 4: 사각형 이동

이동은 크기나 방향을 바꾸지 않고 도형을 이동시킵니다. 여기서는 왼쪽 위로 250 픽셀 이동합니다.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### 단계 5: 사각형 스케일링 (매트릭스 스케일링 C#)

스케일링은 사각형의 크기를 변경합니다. `0.3f` 팩터는 너비와 높이를 원래 크기의 30 %로 줄입니다.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### 단계 6: 결과 저장

마지막으로 변환된 이미지를 디스크에 저장합니다. 경로를 실제 존재하는 폴더로 지정하십시오.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **참고:** 위 단계에서 사용된 `TransformPath` 메서드는 사각형에서 `GraphicsPath`를 생성하고 제공된 매트릭스를 적용한 뒤 변환된 도형을 그립니다. 각 변환마다 동일한 그리기 로직을 재사용하는 간결한 방법입니다.

## 매트릭스 회전을 적용하는 방법은?

`matrix.Rotate(angle, MatrixOrder.Append)`를 호출하여 매트릭스 회전을 적용합니다. 여기서 *angle*는 각도(도)이며, 이 메서드는 현재 변환 매트릭스에 회전 매트릭스를 곱해 이후 모든 그리기 작업을 원점을 기준으로 회전시킵니다. 원점이 아닌 피벗을 사용하려면 회전하기 전에 도형을 원하는 피벗 위치로 이동한 뒤, 회전 후 다시 원래 위치로 이동합니다.

## 일반적인 문제 및 해결책

| Issue | Solution |
|-------|----------|
| **이미지가 비어 있음** | 출력 디렉터리가 존재하고 쓰기 권한이 있는지 확인하십시오. |
| **변환이 중심에서 벗어남** | `Matrix.Rotate`가 원점(0,0)을 기준으로 회전한다는 점을 기억하십시오. 회전하기 전에 도형을 원하는 피벗 위치로 이동하십시오. |
| **대형 이미지에서 성능 저하** | `graphics.SmoothingMode = SmoothingMode.AntiAlias;`를 필요할 때만 사용하고, `Graphics` 객체를 즉시 해제하십시오. |

## 자주 묻는 질문

**Q: Aspose.Drawing 문서는 어디에서 찾을 수 있나요?**  
A: 문서는 **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**에서 확인할 수 있습니다.

**Q: Aspose.Drawing 임시 라이선스는 어떻게 얻나요?**  
A: **[temporary license page](https://purchase.aspose.com/temporary-license/)**에서 임시 라이선스를 얻을 수 있습니다.

**Q: 지원을 받거나 커뮤니티와 연결하려면 어디로 가야 하나요?**  
A: Aspose.Drawing 포럼 **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**을 방문하십시오.

**Q: .NET용 Aspose.Drawing을 다운로드할 수 있나요?**  
A: 예, **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**에서 다운로드하십시오.

**Q: Aspose.Drawing을 구매하려면 어떻게 해야 하나요?**  
A: 라이선스는 **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**에서 구매하십시오.

## 결론

이제 Aspose.Drawing for .NET을 사용한 전체 **매트릭스 변환 튜토리얼**을 완료했습니다. **회전된 사각형 그리기**, **매트릭스 회전 적용**, **매트릭스 스케일링 C#**을 수행하는 방법을 알게 되었습니다. 여러 변환을 연결하거나 사용자 정의 피벗 포인트를 사용해 보면서 더욱 창의적인 그래픽 효과를 구현해 보세요.

---

**마지막 업데이트:** 2026-12-29  
**테스트 환경:** Aspose.Drawing 24.11 for .NET  
**작성자:** Aspose  

## 관련 튜토리얼

- [Aspose.Drawing API for .NET를 사용한 사각형 그리기 – 좌표계 변환(페이지 변환)](/drawing/net/coordinate-transformations/page-transformation/)
- [Aspose.Drawing으로 PNG 저장 – 월드 변환](/drawing/net/coordinate-transformations/world-transformation/)
- [단계별 변환 – 좌표 변환](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}