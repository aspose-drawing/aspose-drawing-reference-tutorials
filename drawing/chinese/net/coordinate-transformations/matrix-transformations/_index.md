---
date: 2026-12-29
description: 了解如何在 .NET 中使用 Aspose.Drawing 的矩阵 API 旋转矩形。本教程展示了绘制旋转矩形、在 C# 中应用矩阵旋转、平移和缩放的方式。
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing 中的矩阵变换
og_description: 了解如何在 .NET 中使用 Aspose.Drawing 的矩阵 API 旋转矩形。本教程展示了绘制旋转矩形、在 C# 中应用矩阵旋转、平移和缩放的方式。
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: 使用 Aspose.Drawing 矩阵 API 旋转矩形的方法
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
title: 使用 Aspose.Drawing 矩阵 API 旋转矩形的方法
url: /zh/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Drawing 矩阵 API 旋转矩形

## 介绍

在本 **矩阵变换教程** 中，您将学习如何使用 Aspose.Drawing 的 `Matrix` 类 **旋转矩形**。无论您是在构建图表编辑器、生成自动化报告，还是为服务器端服务添加视觉效果，掌握矩阵变换对于在 Windows、Linux 和 macOS 上生成专业外观的输出都是必不可少的。

## 快速回答
- **本教程涵盖哪些内容？** 演示如何使用 Aspose.Drawing 的矩阵 API 旋转、平移和缩放矩形。  
- **需要许可证吗？** 开发阶段可使用免费试用版；生产环境需要商业许可证。  
- **支持哪些 .NET 版本？** .NET Framework 4.5+、.NET Core 3.1+、.NET 5/6/7 及更高版本。  
- **实现需要多长时间？** 完整示例大约需要 10‑15 分钟。  
- **可以看到输出图像吗？** 可以——教程会保存 PNG，您可以立即打开查看。

## 如何旋转矩形？

加载一个 500 × 500 像素的位图，创建一个 `Matrix`，将其旋转 15 度，然后绘制矩形——这就是在 Aspose.Drawing 中旋转矩形的核心。下面的步骤会逐行带您了解代码，您可以直接复制粘贴并即时看到结果。

## 什么是矩阵变换教程？

矩阵变换教程解释如何使用 3 × 3 仿射矩阵来移动、旋转、缩放或剪切图形原语。在 Aspose.Drawing 中，`Matrix` 类封装了这些操作，允许任何 `GraphicsPath` 或形状通过单个可复用对象进行变换。

## 为什么选择 Aspose.Drawing 进行矩阵变换？

Aspose.Drawing 可在 **三大操作系统**（Windows、Linux、macOS）上运行，并且在典型服务器硬件上每次操作可在 **200 ms** 以下渲染最高 **10,000 × 10,000 px** 的图像。该库提供 **100 % GDI+ API 兼容性**，因此您可以在不重写逻辑的情况下迁移现有 System.Drawing 代码，同时避免了 System.Drawing.Common 在非 Windows 平台上的授权限制。

## 前置条件

- 一个可用的 C# 开发环境（Visual Studio、Rider 或 VS Code）。  
- 已安装 Aspose.Drawing for .NET ——从官方站点 **[Aspose.Drawing 下载页面（主）](https://releases.aspose.com/drawing/net/)** 或 **[Aspose.Drawing 下载页面（次）](https://releases.aspose.com/drawing/net/)** 下载（如果尚未下载）。  
- 对位图画布、矩形和图形路径有基本了解。

## 导入命名空间

`Bitmap` 类表示可在内存中操作的图像，您可以在其上绘图。  
`Graphics` 为该位图提供绘图方法。  
`Matrix` 定义应用于图形对象的仿射变换。

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

这些命名空间让您能够访问用于变换的 `Bitmap`、`Graphics` 和 `Matrix` 类。

## 步骤指南

下面是简明的编号演练。每一步包括简短说明以及您需要的完整代码（代码块保持原样）。

### 步骤 1：设置画布

创建一个位图作为绘图表面。我们还使用中性灰色背景进行清除，以便变换后的形状更加突出。

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **专业提示：** 使用 `Format32bppPArgb` 可在后续进行抗锯齿时确保正确的 Alpha 处理。

### 步骤 2：定义原始矩形

此矩形是我们将要变换的基础形状。其坐标选取在画布范围内，以确保完整显示。

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### 步骤 3：旋转矩形（绘制旋转后的矩形）

`Matrix` 类是 Aspose.Drawing 对 3 × 3 仿射变换矩阵的表示，用于旋转、缩放和位移。我们现在 **对矩阵进行 15 度的旋转**，围绕原点。辅助方法 `TransformPath` 会创建 `GraphicsPath`，应用给定矩阵，并绘制变换后的形状。后文展示的 `TransformPath` 方法接受一个 lambda，lambda 中会收到一个 `Matrix` 实例。

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### 步骤 4：平移矩形

平移会在不改变大小或方向的情况下移动形状。这里我们将其向左上方移动 250 像素。

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### 步骤 5：缩放矩形（matrix scaling C#）

缩放会改变矩形的尺寸。`0.3f` 的因子将宽度和高度均缩小至原始的 30 %。

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### 步骤 6：保存结果

最后，将变换后的图像写入磁盘。请将路径调整为您机器上实际存在的文件夹。

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **注意：** `TransformPath` 方法（在上述步骤中使用）会根据矩形创建 `GraphicsPath`，应用提供的矩阵，并绘制变换后的形状。这是一种简洁的方式，可在每次变换时复用相同的绘图逻辑。

## 如何应用矩阵旋转？

通过调用 `matrix.Rotate(angle, MatrixOrder.Append)` 来应用矩阵旋转，其中 *angle* 为度数。此方法将当前变换矩阵乘以一个旋转矩阵，使随后所有的绘图操作围绕原点旋转。若需围绕非原点的枢轴点旋转，先将形状平移到目标枢轴点，再旋转，最后平移回去。

## 常见问题与解决方案

| 问题 | 解决方案 |
|-------|----------|
| **图像为空白** | 确认输出目录已存在且您拥有写入权限。 |
| **变换出现偏移** | 记住 `Matrix.Rotate` 是围绕原点 (0,0) 旋转。旋转前先将形状平移到期望的枢轴点。 |
| **大图像性能下降** | 仅在需要时使用 `graphics.SmoothingMode = SmoothingMode.AntiAlias;`，并及时释放 `Graphics` 对象。 |

## 常见问答

**问：在哪里可以找到 Aspose.Drawing 文档？**  
答：文档可在 **[Aspose.Drawing .NET API 参考](https://reference.aspose.com/drawing/net/)** 查看。

**问：如何获取 Aspose.Drawing 的临时许可证？**  
答：获取临时许可证请访问 **[临时许可证页面](https://purchase.aspose.com/temporary-license/)**。

**问：在哪里可以获取支持或加入社区？**  
答：访问 Aspose.Drawing 论坛 **[Aspose.Drawing 论坛](https://forum.aspose.com/c/drawing/44)**。

**问：可以下载 Aspose.Drawing for .NET 吗？**  
答：可以，从 **[Aspose.Drawing 下载页面](https://releases.aspose.com/drawing/net/)** 下载。

**问：如何购买 Aspose.Drawing？**  
答：在 **[Aspose.Drawing 购买页面](https://purchase.aspose.com/buy)** 进行购买。

## 结论

您已完成使用 Aspose.Drawing for .NET 的完整 **矩阵变换教程**。您现在知道如何 **绘制旋转矩形**、**应用矩阵旋转**，以及在任意形状上执行 **matrix scaling C#**。尝试链式多个变换或使用自定义枢轴点，以解锁更丰富的创意图形效果。

---

**最后更新：** 2026-12-29  
**测试版本：** Aspose.Drawing 24.11 for .NET  
**作者：** Aspose  

## 相关教程

- [How to Draw Rectangle – Coordinate System Transformation (Page Transformation) using Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [How to Save PNG with Aspose.Drawing – World Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Step by Step Transformation – Coordinate Transformations](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}