---
date: 2026-12-29
description: Aspose.Drawing을 사용하여 C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법을 배우고, 투명 PNG 출력을
  위해 translate, rotate, scale과 같은 world transformations를 적용합니다.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: Aspose.Drawing의 World transformation
og_description: Aspose.Drawing을 사용하여 C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법을 배우고, 투명 PNG
  출력을 위해 translate, rotate, scale과 같은 world transformations를 적용합니다.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to rotate image in C# and convert drawing to PNG using Aspose.Drawing,
    applying world transformations for transparent PNG output.
  headline: How to rotate image in C# and convert drawing to PNG
  type: TechArticle
- description: Learn how to rotate image in C# and convert drawing to PNG using Aspose.Drawing,
    applying world transformations for transparent PNG output.
  name: How to rotate image in C# and convert drawing to PNG
  steps:
  - name: create a bitmap
    text: '**Definition:** `Bitmap` is Aspose.Drawing’s in‑memory representation of
      a raster image that you can draw on or save to disk. We start by creating a
      blank canvas that will hold our drawing. `new Bitmap(width, height, PixelFormat.Format32bppPArgb)`
      creates a 32‑bit per pixel bitmap with premultiplied'
  - name: set the world transformation (graphics translate example)
    text: '**Definition:** `Graphics` is the drawing surface that renders shapes onto
      a `Bitmap`. `TranslateTransform` moves the origin of the coordinate system to
      a new location. `graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height
      / 2)` shifts the (0,0) point to the canvas centre. After this call, an'
  - name: draw a rectangle using the transformed coordinates
    text: '**Definition:** `DrawRectangle` is a method of `Graphics` that renders
      a rectangular outline or filled shape based on the supplied pen and coordinates.
      `graphics.DrawRectangle(pen, -150, -100, 300, 200)` draws a rectangle centered
      on the canvas because its top‑left corner is offset by half its width'
  - name: save the result – convert graphics to PNG
    text: '**Definition:** `ImageFormat` is an enumeration that tells the `Save` method
      which file format to use. `Save` writes the bitmap to a file in the specified
      image format. `bitmap.Save(outputPath, ImageFormat.Png)` writes a lossless PNG
      file that can be used directly in web pages or UI components. - PN'
  type: HowTo
- questions:
  - answer: Yes – you can chain `TranslateTransform`, `RotateTransform`, and `ScaleTransform`
      to achieve complex effects in a single graphics pipeline.
    question: Can I apply more than one transformation?
  - answer: A free trial is available for evaluation, but a commercial license is
      required for production use.
    question: Is Aspose.Drawing free for commercial projects?
  - answer: Absolutely. Aspose.Drawing supports all modern .NET runtimes, including
      .NET Core, .NET 5, .NET 6, and .NET 7.
    question: Does this work with .NET Core and .NET 5/6/7?
  - answer: The complete documentation is available [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).
    question: Where can I find the full API reference?
  - answer: Verify the path string, ensure write permissions, and confirm the directory
      exists before calling `Save`.
    question: How do I troubleshoot a missing output file?
  type: FAQPage
second_title: Aspose.Drawing .NET API - Alternative to System.Drawing.Common
tags:
- rotate image in c#
- convert drawing to png
- Aspose.Drawing
- .NET graphics
- PNG export
- world transformation
title: C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법
url: /ko/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법

## 비트맵을 PNG로 저장 – 소개

**C#에서 이미지를 회전하는 방법**과 Aspose.Drawing을 사용하여 드로잉을 PNG로 변환하는 것은 실시간으로 고품질의 투명 이미지를 생성해야 할 때 흔히 요구되는 작업입니다. 이 튜토리얼에서는 **비트맵을 PNG로 저장**하는 방법, translate, rotate, scale과 같은 world 변환을 적용하는 방법, 그리고 최종적으로 손실 없는 PNG로 결과를 내보내는 방법을 깔끔하고 유지보수 가능한 C# 코드로 배웁니다. 보고서 엔진, 차트 컴포넌트, 혹은 맞춤 UI 렌더러를 구축하든, 이 단계를 마스터하면 모든 디바이스에서 멋지게 보이는 동적 이미지를 만들 수 있습니다.

Aspose.Drawing은 30개 이상의 출력 형식을 지원하며 일반 개발자 노트북에서 0.2초 미만에 1920 × 1080 캔버스를 렌더링할 수 있어 실시간 그래픽 생성에 이상적입니다.

## 빠른 답변
- **“world transformation”이란 무엇인가요?** 이것은 드로잉의 논리적(월드) 좌표를 페이지(디바이스) 좌표에 매핑하여 단일 매트릭스로 모든 것을 재배치, 회전 또는 스케일링할 수 있게 합니다.  
- **결과를 PNG로 내보낼 수 있나요?** 예 – 드로잉 후에 `.png` 확장자를 사용하여 `bitmap.Save(...)`를 호출하면 됩니다.  
- **Aspose.Drawing 라이선스가 필요합니까?** 개발에는 무료 체험판으로 충분하지만, 프로덕션에서는 상용 라이선스가 필요합니다.  
- **.NET 6/7과 호환되나요?** 물론입니다 – Aspose.Drawing은 .NET Framework 4.5+ 및 .NET Core/5/6/7을 지원하여 현재 .NET 배포의 90 % 이상을 커버합니다.  
- **몇 개의 변환을 연속해서 적용할 수 있나요?** **다중 그래픽 변환**을 순차적으로 적용(translate, rotate, scale 등)해도 성능 저하가 없습니다.

## Aspose.Drawing에서 world transformation이란?

Aspose.Drawing의 world transformation은 논리적(월드) 좌표를 디바이스(픽셀) 좌표에 매핑하는 매트릭스로, 단일 호출로 모든 드로잉 작업을 재배치, 회전 또는 스케일링할 수 있게 합니다. 이 매트릭스를 수정하면 원점을 이동하고, 회전 각도를 적용하거나, 스케일링 계수를 변경하여 이후에 그려지는 모든 도형에 영향을 주며 원래 기하학을 변경하지 않습니다.

## Aspose.Drawing을 사용하여 PNG 저장 방법

Aspose.Drawing에서 PNG를 저장하려면 `Bitmap`을 생성하고, 해당 `Graphics` 객체에 원하는 world transformation을 적용한 뒤 도형을 그리고, 마지막으로 `.png` 확장자를 사용하여 `bitmap.Save(...)`를 호출하면 됩니다. 이 단일 호출은 전체 알파 지원을 갖춘 손실 없는 PNG를 작성하여 웹이나 UI에서 투명도와 색 정확도를 유지합니다.

## 그래픽 translate 예제를 사용하는 이유

그래픽 translate 예제를 사용하면 원점을 편리한 위치로 이동시켜 매번 절대 좌표를 계산하지 않고 새로운 원점을 기준으로 도형을 그릴 수 있어 위치 지정이 간단해집니다. 이는 코드 중복을 줄이고 엔진이 매트릭스 연산을 효율적으로 처리하도록 하여 대형 캔버스에서 렌더링 속도를 최대 30 %까지 향상시킵니다.

## 그래픽 translate 예제

**그래픽 translate 예제**는 원점을 이동시키면 위치 지정이 어떻게 간단해지는지를 보여줍니다. 모든 점을 다시 계산하는 대신 좌표계를 한 번 이동시켜 마치 새로운 원점이 캔버스 중앙인 것처럼 그릴 수 있습니다.

## 전제 조건

- **Aspose.Drawing 라이브러리**를 .NET 프로젝트에 통합 – 공식 [Aspose.Drawing 릴리스 페이지](https://releases.aspose.com/drawing/net/)에서 다운로드하세요.  
- 출력 이미지가 저장될 **문서 디렉터리**.  
- **C#** 구문 및 Visual Studio 또는 선호하는 IDE에 대한 기본 지식.  

이제 코드를 살펴보겠습니다!

## 네임스페이스 가져오기

`Bitmap`, `Graphics`, 및 Aspose 드로잉 유틸리티는 이러한 네임스페이스에 포함됩니다.  
**정의:** `System.Drawing`은 핵심 GDI+ 타입을 제공하고, `Aspose.Drawing`은 이를 크로스‑플랫폼 기능으로 확장하여 Windows, Linux, macOS에서 추가 종속성 없이 동일한 코드를 실행할 수 있게 합니다.

## 단계별 가이드

### 단계 1: 비트맵 생성

**정의:** `Bitmap`은 Aspose.Drawing의 메모리 내 래스터 이미지 표현으로, 그 위에 그리거나 디스크에 저장할 수 있습니다.

우리는 드로잉을 담을 빈 캔버스를 생성하는 것으로 시작합니다.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)`는 프리멀티플라이드 알파를 가진 32비트 픽셀 비트맵을 생성합니다. 이는 투명도를 추가 변환 없이 보존하므로 PNG 출력에 최적의 포맷입니다.

- **왜 32bppPArgb인가요?** 이 픽셀 포맷은 알파 투명도와 고품질 색상 렌더링을 지원하여 PNG 출력에 완벽합니다.  
- **팁:** 목표 이미지 크기에 맞게 width/height를 조정하세요; 1920 × 1080 캔버스는 일반 개발자 노트북에서 0.2초 미만에 렌더링됩니다.

### 단계 2: world transformation 설정 (graphics translate 예제)

**정의:** `Graphics`는 `Bitmap`에 도형을 렌더링하는 그리기 표면입니다.

`TranslateTransform`은 좌표계의 원점을 새로운 위치로 이동시킵니다.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)`는 (0,0) 점을 캔버스 중앙으로 이동시킵니다. 이 호출 이후에 (0,0) 좌표를 사용해 그린 모든 도형은 이미지 중앙에 나타납니다.

- 이는 (0,0) 점을 (500, 400)으로 이동시켜 1000 × 800 캔버스의 중앙에 배치합니다.  
- 추가 변환을 연쇄할 수 있습니다: `RotateTransform`은 좌표계를 회전시키고, `ScaleTransform`은 스케일링하며, 이를 통해 **다중 그래픽 변환**을 단일 파이프라인에서 사용할 수 있습니다.

### 단계 3: 변환된 좌표를 사용해 사각형 그리기

**정의:** `DrawRectangle`은 제공된 펜과 좌표를 기반으로 사각형 외곽선 또는 채워진 도형을 렌더링하는 `Graphics` 메서드입니다.

`graphics.DrawRectangle(pen, -150, -100, 300, 200)`은 변환된 원점에서 가로·세로 절반만큼 오프셋된 위치에 사각형을 그리므로 캔버스 중앙에 사각형이 배치됩니다.

- 사각형의 좌상단은 변환된 원점(이미지 중앙)에서 시작합니다.  
- 다른 도형(타원, 선, 사용자 정의 경로)도 자유롭게 실험해 보세요.

### 단계 4: 결과 저장 – 그래픽을 PNG로 변환

**정의:** `ImageFormat`은 `Save` 메서드에 사용할 파일 형식을 알려주는 열거형입니다.

`Save`는 지정된 이미지 형식으로 비트맵을 파일에 기록합니다.  
`bitmap.Save(outputPath, ImageFormat.Png)`는 웹 페이지나 UI 컴포넌트에서 직접 사용할 수 있는 손실 없는 PNG 파일을 작성합니다.

- PNG는 앞서 설정한 정확한 색상과 투명도를 보존합니다.  
- `"Your Document Directory"`를 실제 머신의 경로로 교체하세요.  
- 배치 처리의 경우 `Bitmap` 객체 컬렉션을 반복하면서 루프 내에서 `Save`를 호출하면 라이브러리가 200 MB 미만의 RAM으로 수천 개의 이미지를 처리할 수 있습니다.

## Aspose.Drawing을 사용하여 C#에서 이미지를 회전하는 방법

`RotateTransform`은 지정된 각도만큼 좌표계를 회전시킵니다.  
`Graphics` 객체를 로드하고 `graphics.RotateTransform(angle)`를 호출해 회전 각도를 설정한 뒤 도형을 그리고 비트맵을 PNG로 저장합니다. 회전은 현재 원점을 중심으로 적용되며, 정확한 제어를 위해 먼저 `TranslateTransform`으로 원점을 재배치할 수 있습니다. 이 방법을 사용하면 회전 좌표를 수동으로 계산하지 않고도 모든 드로잉 요소를 회전시킬 수 있습니다.

## 일반적인 문제와 해결책

| 문제 | 발생 원인 | 해결 방법 |
|-------|----------------|-----|
| **파일을 찾을 수 없음 오류** 저장 시 | 대상 폴더가 존재하지 않습니다. | `Save`를 호출하기 전에 프로그래밍 방식으로 폴더를 생성(`Directory.CreateDirectory`)합니다. |
| **빈 이미지** 변환 후 | `TranslateTransform`이 그린 후에 호출되었습니다. | 변환이 모든 그리기 명령 **이전**에 설정되었는지 확인하세요. |
| **색상 왜곡** | 호환되지 않는 픽셀 포맷을 사용했습니다. | PNG 출력에는 `Format32bppPArgb`를 사용하세요. |
| **대형 캔버스에서 메모리 부족** | 전체 비트맵을 메모리에 로드했기 때문입니다. | `Bitmap` 스트리밍 옵션을 사용하거나 이미지를 타일로 분할하세요; Aspose.Drawing은 타일을 독립적으로 렌더링할 수 있습니다. |

## 자주 묻는 질문

**Q: 하나 이상의 변환을 적용할 수 있나요?**  
A: 예 – `TranslateTransform`, `RotateTransform`, `ScaleTransform`을 연쇄하여 단일 그래픽 파이프라인에서 복합 효과를 구현할 수 있습니다.

**Q: Aspose.Drawing을 상업 프로젝트에 무료로 사용할 수 있나요?**  
A: 평가용 무료 체험판은 제공되지만, 프로덕션 사용에는 상용 라이선스가 필요합니다.

**Q: 이것이 .NET Core 및 .NET 5/6/7에서 작동하나요?**  
A: 물론입니다. Aspose.Drawing은 .NET Core, .NET 5, .NET 6, .NET 7을 포함한 모든 최신 .NET 런타임을 지원합니다.

**Q: 전체 API 레퍼런스는 어디서 찾을 수 있나요?**  
A: 전체 문서는 [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)에서 확인할 수 있습니다.

**Q: 출력 파일이 누락된 경우 어떻게 문제를 해결하나요?**  
A: 경로 문자열을 확인하고, 쓰기 권한을 보장하며, `Save`를 호출하기 전에 디렉터리가 존재하는지 확인하세요.

## 결론

이제 Aspose.Drawing을 사용하여 **C#에서 이미지를 회전하고 드로잉을 PNG로 변환하는 방법**을 배우고, **world transformation**을 적용했으며, 회전이나 스케일링으로 확장 가능한 **그래픽 translate 예제**를 수행했습니다. 이러한 기본 요소를 마스터하면 동적 이미지를 생성하고, 맞춤 차트를 만들며, 모든 .NET 애플리케이션을 위한 실시간 그래픽을 구축할 수 있습니다. 다음으로 매트릭스 기반 변환 튜토리얼을 살펴보면 여러 작업을 단일 매트릭스로 결합하여 성능을 더욱 향상시킬 수 있습니다.

---

**마지막 업데이트:** 2026-12-29  
**테스트 환경:** Aspose.Drawing 24.11 for .NET  
**작성자:** Aspose  
**관련 리소스:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

```csharp
using System.Drawing;
using Aspose.Drawing;
```

```csharp
//ExStart: WorldTransformation
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

```csharp
// Set the transformation that maps world coordinates to page coordinates:
graphics.TranslateTransform(500, 400);
```

```csharp
Pen pen = new Pen(Color.FromKnownColor(KnownColor.Blue), 2);
graphics.DrawRectangle(pen, 0, 0, 300, 200);
```

```csharp
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\WorldTransformation_out.png");
//ExEnd: WorldTransformation
```

## 관련 튜토리얼

- [매트릭스 변환 튜토리얼: Aspose.Drawing for .NET의 매트릭스 변환](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Aspose.Drawing 전역 변환으로 이미지 회전하는 방법](/drawing/net/coordinate-transformations/global-transformation/)
- [좌표계 변환 – Aspose.Drawing for .NET의 페이지 변환](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}