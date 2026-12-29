---
date: 2026-12-29
description: 了解如何在 .NET 中使用 Aspose.Drawing 的 matrix API 旋轉矩形。本教學示範如何繪製旋轉矩形、在 C# 中套用矩陣旋轉、平移與縮放。
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing 中的矩陣變換
og_description: 了解如何使用 Aspose.Drawing matrix API 旋轉矩形。本指南涵蓋在 C# 中繪製旋轉矩形、套用矩陣旋轉、平移與縮放。
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: 如何使用 Aspose.Drawing matrix API 旋轉矩形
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
title: 如何使用 Aspose.Drawing matrix API 旋轉矩形
url: /zh-hant/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Drawing 矩陣 API 旋轉矩形

## 簡介

在本 **矩陣變換教學** 中，您將學習如何使用 Aspose.Drawing 的 `Matrix` 類別 **旋轉矩形**。無論您是在構建圖表編輯器、生成自動化報告，或為伺服器端服務加入視覺效果，精通矩陣變換對於在 Windows、Linux 與 macOS 上產生專業外觀的輸出都是必不可少的。

## 快速解答
- **這個教學涵蓋什麼內容？** 它示範如何使用 Aspose.Drawing 的矩陣 API 旋轉、平移和縮放矩形。  
- **我需要授權嗎？** 免費試用可用於開發；商業授權在正式環境中是必需的。  
- **支援哪些 .NET 版本？** .NET Framework 4.5+、.NET Core 3.1+、.NET 5/6/7 及更高版本。  
- **實作需要多長時間？** 完整範例大約需要 10‑15 分鐘。  
- **我可以看到輸出圖像嗎？** 可以 — 教學會儲存 PNG，您可以立即開啟。

## 如何旋轉矩形？

載入一個 500 × 500 像素的 bitmap，建立一個 `Matrix`，將其旋轉 15 度，然後繪製矩形 —— 這就是在 Aspose.Drawing 中旋轉矩形的核心。以下步驟會逐行說明程式碼，讓您可以直接複製貼上並立即看到結果。

## 什麼是矩陣變換教學？

矩陣變換教學說明如何使用 3 × 3 仿射矩陣來移動、旋轉、縮放或剪切圖形基元。在 Aspose.Drawing 中，`Matrix` 類別封裝了這些操作，允許任何 `GraphicsPath` 或形狀以單一可重用的物件進行變換。

## 為什麼使用 Aspose.Drawing 進行矩陣變換？

Aspose.Drawing 可在 **三大作業系統**（Windows、Linux、macOS）上執行，且在一般伺服器硬體上，每次操作可在 **200 ms** 內渲染最高 **10,000 × 10,000 px** 的圖像。此函式庫提供 **100 % GDI+ API 相容性**，因此您可以在不重新編寫程式邏輯的情況下遷移現有 System.Drawing 程式碼，同時避免在非 Windows 平台上 System.Drawing.Common 所受的授權限制。

## 先決條件

- 一個可正常運作的 C# 開發環境（Visual Studio、Rider 或 VS Code）。  
- 已安裝 Aspose.Drawing for .NET — 從官方網站下載 **[Aspose.Drawing 下載頁面（主要）](https://releases.aspose.com/drawing/net/)** 或 **[Aspose.Drawing 下載頁面（次要）](https://releases.aspose.com/drawing/net/)**（若尚未下載）。  
- 基本了解 bitmap 畫布、矩形與圖形路徑。

## 匯入命名空間

`Bitmap` 類別代表可在記憶體中的影像，您可以在其上繪圖。  
`Graphics` 為該 bitmap 提供繪圖方法。  
`Matrix` 定義套用於圖形物件的仿射變換。

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

這些命名空間讓您取得用於變換的 `Bitmap`、`Graphics` 與 `Matrix` 類別。

## 逐步指南

以下是一個簡潔的編號步驟說明。每一步都包含簡短說明以及您需要的完整程式碼（程式碼區塊保持原樣）。

### 步驟 1：設定畫布

建立一個 bitmap 作為繪圖表面。我們同時以中性灰色背景清除它，使變換後的形狀更為突出。

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **小技巧：** 使用 `Format32bppPArgb` 可確保在稍後套用抗鋸齒時正確處理 alpha。

### 步驟 2：定義原始矩形

此矩形是我們將要變換的基礎形狀。其座標選擇使其保持在畫布範圍內。

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### 步驟 3：旋轉矩形（繪製旋轉後的矩形）

`Matrix` 類別是 Aspose.Drawing 用於旋轉、縮放與平移的 3 × 3 仿射變換矩陣的表示。我們現在 **套用矩陣旋轉**，將 15 度繞原點旋轉。輔助方法 `TransformPath` 會建立 `GraphicsPath`，套用給定的矩陣，並繪製變換後的形狀。稍後顯示的 `TransformPath` 輔助方法接受一個傳入 `Matrix` 實例的 lambda。

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### 步驟 4：平移矩形

平移會在不改變尺寸或方向的情況下移動形狀。此處我們將其向左上平移 250 像素。

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### 步驟 5：縮放矩形（矩陣縮放 C#）

縮放會改變矩形的尺寸。`0.3f` 的因子將寬度與高度皆縮減至原始的 30 %。

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### 步驟 6：儲存結果

最後，將變換後的影像寫入磁碟。請調整路徑指向您機器上已存在的資料夾。

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **注意：** 在上述步驟中使用的 `TransformPath` 方法會從矩形建立 `GraphicsPath`，套用提供的矩陣，並繪製變換後的形狀。這是一種簡潔的方式，可在每次變換時重複使用相同的繪圖邏輯。

## 如何套用矩陣旋轉？

您可以透過呼叫 `matrix.Rotate(angle, MatrixOrder.Append)` 來套用矩陣旋轉，其中 *angle* 為角度（度）。此方法將目前的變換矩陣與旋轉矩陣相乘，使所有後續的繪圖操作繞原點旋轉。若旋轉中心非原點，請先將形狀平移至目標樞紐點，旋轉後再平移回去。

## 常見問題與解決方案

| 問題 | 解決方案 |
|-------|----------|
| **圖像顯示空白** | 確保輸出目錄存在且您具有寫入權限。 |
| **變換看起來偏移中心** | 記得 `Matrix.Rotate` 會繞原點 (0,0) 旋轉。旋轉前先將形狀平移至目標樞紐點。 |
| **大型圖像效能延遲** | 僅在需要時使用 `graphics.SmoothingMode = SmoothingMode.AntiAlias;`，並及時釋放 `Graphics` 物件。 |

## 常見問題

**Q: 我可以在哪裡找到 Aspose.Drawing 文件？**  
A: 文件可在 **[Aspose.Drawing .NET API 參考](https://reference.aspose.com/drawing/net/)** 取得。

**Q: 我如何取得 Aspose.Drawing 的臨時授權？**  
A: 請在 **[臨時授權頁面](https://purchase.aspose.com/temporary-license/)** 取得臨時授權。

**Q: 我可以在哪裡尋求支援或加入社群？**  
A: 請造訪 Aspose.Drawing 論壇 **[Aspose.Drawing 論壇](https://forum.aspose.com/c/drawing/44)**。

**Q: 我可以下載 Aspose.Drawing for .NET 嗎？**  
A: 可以，請從 **[Aspose.Drawing 下載頁面](https://releases.aspose.com/drawing/net/)** 下載。

**Q: 我該如何購買 Aspose.Drawing？**  
A: 請在 **[Aspose.Drawing 購買頁面](https://purchase.aspose.com/buy)** 購買授權。

## 結論

您已完成使用 Aspose.Drawing for .NET 的完整 **矩陣變換教學**。您已了解如何 **繪製旋轉矩形**、**套用矩陣旋轉**，以及在任意形狀上執行 **矩陣縮放 C#**。可嘗試串接多個變換或使用自訂樞紐點，以發掘更多創意圖形效果。

---

**Last Updated:** 2026-12-29  
**Tested with:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  

## 相關教學

- [如何使用 Aspose.Drawing API for .NET 繪製矩形 – 坐標系統變換（頁面變換）](/drawing/net/coordinate-transformations/page-transformation/)
- [如何使用 Aspose.Drawing 儲存 PNG – 世界變換](/drawing/net/coordinate-transformations/world-transformation/)
- [逐步變換 – 坐標變換](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}