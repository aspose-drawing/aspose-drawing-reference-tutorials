---
date: 2026-12-12
description: 了解如何使用 Aspose.Drawing API，這是 .NET 開發人員的跨平台替代方案，批量將圖像裁剪為 PNG。
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: 圖像裁剪教學 – Aspose.Drawing
og_description: 了解如何使用 Aspose.Drawing 快速批量裁剪圖像為 PNG，這是 .NET 開發人員的跨平台替代方案 System.Drawing。遵循逐步說明，高效處理多個檔案。
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: 如何使用 Aspose.Drawing for .NET 批量裁剪圖像為 PNG
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to batch crop images to PNG using the Aspose.Drawing API,
    the cross‑platform alternative to System.Drawing for .NET developers.
  headline: How to batch crop images to PNG using Aspose.Drawing for .NET
  type: TechArticle
- description: Learn how to batch crop images to PNG using the Aspose.Drawing API,
    the cross‑platform alternative to System.Drawing for .NET developers.
  name: How to batch crop images to PNG using Aspose.Drawing for .NET
  steps:
  - name: Create a bitmap canvas
    text: '`Bitmap` is Aspose.Drawing''s in‑memory representation of an image, providing
      pixel‑level access and format control. We start with a blank canvas sized to
      hold the cropped result. Adjust the width and height to match the dimensions
      of the area you plan to extract.'
  - name: Create a graphics object
    text: '`Graphics` is the drawing surface that lets you render shapes, text, or
      other images onto a Bitmap. A `Graphics` object lets us draw onto the canvas.
      The `InterpolationMode` controls how pixel values are calculated during scaling
      or transformation—`NearestNeighbor` works well for sharp edges.'
  - name: Load the image to crop
    text: '`Image` (or `Bitmap`) loads the source file into memory, ready for manipulation.
      Load the source image. Make sure the path points to an existing file; otherwise
      an exception will be thrown.'
  - name: Define source and destination rectangles
    text: '`Rectangle` objects describe the region of the source image to keep and
      where it should be placed on the destination canvas. The `sourceRectangle` tells
      the API which part of the original image to keep. Here we pick the top‑left
      50 × 40 pixel area. By assigning the same rectangle to `destinationRect`'
  - name: Perform the crop operation
    text: '`Graphics.DrawImage` copies the defined portion of `image` onto our blank
      `bitmap`. This is the core **crop image to PNG** operation. The method respects
      the source rectangle and writes only the selected pixels to the destination
      bitmap.'
  - name: Save the cropped image (crop image to PNG)
    text: '`Bitmap.Save` writes the in‑memory bitmap to a file using the specified
      format. Finally, write the canvas to disk as a PNG file. PNG preserves any alpha
      channel and provides lossless quality—ideal for UI assets.'
    type: HowTo
- questions:
  - answer: Yes, Aspose.Drawing supports a wide range of formats (PNG, JPEG, BMP,
      GIF, TIFF, etc.), so you can crop virtually any image type.
    question: Can I crop images of any format using Aspose.Drawing?
  - answer: Absolutely. You can combine `GraphicsPath`, `Matrix` transformations,
      or use the `ImageProcessor` class for more complex selections like circular
      crops.
    question: Are there advanced cropping options available?
  - answer: Yes. After the first crop, you can reuse the resulting bitmap as the new
      source and repeat the process to chain multiple crops.
    question: Can I apply multiple crop operations to a single image?
  - answer: Indeed. Its lightweight API and lack of native dependencies make it perfect
      for processing large image collections on servers.
    question: Is Aspose.Drawing suitable for batch image processing?
  - answer: Head over to the [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44)
      to seek assistance and connect with the community.
    question: How can I get support for Aspose.Drawing‑related queries?
  type: FAQPage
second_title: Aspose.Drawing .NET API – Alternative to System.Drawing.Common
tags:
- batch image cropping
- Aspose.Drawing
- .NET image processing
- PNG conversion
title: 如何使用 Aspose.Drawing for .NET 批量裁剪圖像為 PNG
url: /zh-hant/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Drawing for .NET 批次裁剪圖像為 PNG

在本指南中，您將學習 **如何批次裁剪** 圖像為 PNG，使用 Aspose.Drawing——一個現代的跨平台替代方案，取代 System.Drawing。如果您需要在 .NET 環境中快速、可靠且大規模地 **裁剪圖像為 PNG**，此處即是正確的起點。我們將逐步說明如何載入圖像、定義裁剪區域，並將結果儲存為 PNG 檔案——全部使用 Aspose.Drawing。您還會看到如何將單張圖像的流程擴展為完整的 **批次裁剪** 管線，能在數秒內 **處理多張圖像**。

## 快速回答
- **應該使用哪個函式庫？** Aspose.Drawing for .NET（完整功能的 System.Drawing.Common 替代方案）  
- **基本裁剪需要多久？** 在現代 CPU 上單張圖像通常不到一秒  
- **可以裁剪為 PNG 嗎？** 可以——將裁剪後的 bitmap 另存為 PNG 檔（見第 6 步）  
- **需要授權嗎？** 免費試用可用於開發；正式環境需購買商業授權  
- **支援批次處理嗎？** 絕對支援——將相同步驟包在迴圈中，即可在數秒內處理多個檔案  

## 如何批次裁剪圖像為 PNG？

使用 `new Bitmap(path)` 載入每個來源檔案，為裁剪區域建立相同尺寸的空白 `Bitmap`，使用 `Graphics.DrawImage` 繪製選取的矩形，最後呼叫 `Save("output.png", ImageFormat.Png)`。將這六行程式碼放入 `foreach` 迴圈，遍歷目錄，即可得到完整的批次裁剪解決方案，能在數秒內處理數十張圖像。

## 為什麼在批次裁剪時使用 Aspose.Drawing？

Aspose.Drawing 可在 **Windows、Linux 與 macOS** 上執行，於一般伺服器等級 CPU 上 **0.5 秒內處理 500+ 像素圖像**，且支援 **50+ 種圖像格式**，完整保留 alpha 通道。因為它不依賴本機 GDI+，您可以將相同程式碼部署至容器、Azure App Service 或 AWS Lambda，無需額外函式庫，是大型圖像管線的理想選擇。更多資訊請參閱 [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44)。

## 什麼是「crop image to PNG」？

`crop image to PNG` 操作會從來源 bitmap 中擷取矩形區域，並將該區域寫入 PNG 檔案。PNG 會保留任何 alpha 通道，提供無損壓縮，使得產出的圖像非常適合縮圖、圖示、UI 資源或任何需要高品質與透明度的情境。

## 為什麼 Aspose.Drawing 是 System.Drawing 的替代方案？

Aspose.Drawing 作為 System.Drawing 的即插即用替代品，提供完整的跨平台相容性，免除本機 GDI+ 函式庫的需求。它支援多種像素格式，提供高效能的圖像操作，並具備進階功能，如 alpha 通道處理與廣泛的格式支援，適用於簡單編輯與大規模批次處理。

## 前置條件

在開始之前，請確保您已具備：

- **Aspose.Drawing 函式庫** 已整合至您的 .NET 專案。您可從 [Aspose.Drawing 下載頁面](https://releases.aspose.com/drawing/net/) 取得。  
- 一個包含欲裁剪來源圖像的資料夾。請將程式碼片段中的 `"Your Document Directory"` 替換為您機器上的實際路徑。

## 匯入命名空間

`System.Drawing` 命名空間提供 `Bitmap`、`Graphics` 以及 Aspose.Drawing 延伸的相關型別。

```csharp
using System.Drawing;
```

## 步驟說明指南

### 步驟 1：建立 bitmap 畫布

`Bitmap` 代表儲存在記憶體中的圖像，允許像素層級的操作。  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

我們先建立一個空白畫布，其尺寸足以容納裁剪後的結果。請依照欲擷取區域的寬高調整畫布大小。

### 步驟 2：建立 graphics 物件

`Graphics` 提供在 bitmap 上繪製形狀、文字或其他圖像的繪圖表面。  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

`Graphics` 物件讓我們能在畫布上繪圖。`InterpolationMode` 控制在縮放或變形時像素值的計算方式——`NearestNeighbor` 對於銳利邊緣表現良好。

### 步驟 3：載入要裁剪的圖像

`Image`（或 `Bitmap`）會將來源檔案載入記憶體，準備進行操作。  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

載入來源圖像。請確保路徑指向已存在的檔案，否則會拋出例外。

### 步驟 4：定義來源與目標矩形

`Rectangle` 使用 X、Y、寬度與高度值定義矩形區域。  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` 告訴 API 要保留原圖的哪一部分。此處我們選取左上角 50 × 40 像素的區域。將相同的矩形指派給 `destinationRect`，即可在原尺寸下保留裁剪區域。

### 步驟 5：執行裁剪操作

`Graphics.DrawImage` 會根據指定的來源與目標矩形，將一張圖像的部分複製到另一張圖像上。  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

這就是核心的 **crop image to PNG** 操作。該方法會遵循來源矩形，只將選取的像素寫入目標 bitmap。

### 步驟 6：儲存裁剪後的圖像（crop image to PNG）

`Bitmap.Save` 會將記憶體中的 bitmap 依指定格式寫入檔案。  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

最後，將畫布寫入磁碟為 PNG 檔。PNG 會保留任何 alpha 通道，並提供無損品質——非常適合 UI 資源。

## 如何在迴圈中批次裁剪圖像？

使用 `foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))` 逐一遍歷檔案路徑，在迴圈內重複第 1‑6 步，並將每個結果存入目標資料夾。此模式具線性擴展性，可搭配 `Parallel.ForEach` 平行化以獲得更快的吞吐量，快速且有效率地處理圖像。

## 常見陷阱與技巧

- **像素格式不匹配** – 確保來源圖像與畫布 bitmap 使用相容的像素格式，以免出現顏色偏移。  
- **GDI 物件釋放** – 請將 `Bitmap` 與 `Graphics` 包在 `using` 陳述式中，或手動呼叫 `Dispose()`；否則可能會洩漏非受控資源。  
- **座標錯誤** – 矩形座標採零基礎。若選取的矩形超出來源圖像範圍，將拋出例外。

## 常見問答

**Q: 可以使用 Aspose.Drawing 裁剪任何格式的圖像嗎？**  
A: 可以，Aspose.Drawing 支援多種格式（PNG、JPEG、BMP、GIF、TIFF 等），因此您幾乎可以裁剪任何圖像類型。

**Q: 有進階的裁剪選項嗎？**  
A: 當然。您可以結合 `GraphicsPath`、`Matrix` 變換，或使用 `ImageProcessor` 類別來實作更複雜的選取，例如圓形裁剪。

**Q: 能對同一張圖像執行多次裁剪嗎？**  
A: 可以。第一次裁剪完成後，您可以將產生的 bitmap 作為新來源，重複相同流程以串接多次裁剪。

**Q: Aspose.Drawing 適合用於批次圖像處理嗎？**  
A: 適合。其輕量級 API 以及不依賴本機函式庫的特性，使其在伺服器上處理大量圖像集合時表現出色。

**Q: 如何取得 Aspose.Drawing 相關問題的支援？**  
A: 請前往 [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) 尋求協助，並與社群互動。

## 相關教學

- [載入、將 BMP 轉換為 PNG 及其他格式（使用 Aspose.Drawing）](/drawing/net/image-editing/load-save/)
- [如何為 .NET 授權 Aspose.Drawing – 如何授權 aspose.drawing](/drawing/net/licensing/)
- [如何繪製矩形 – 坐標系統變換（頁面變換）使用 Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)

---

**最後更新：** 2026-12-12  
**測試版本：** Aspose.Drawing 24.11 for .NET  
**作者：** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}