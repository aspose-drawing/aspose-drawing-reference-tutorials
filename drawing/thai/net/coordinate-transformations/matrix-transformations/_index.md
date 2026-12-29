---
date: 2026-12-29
description: เรียนรู้วิธีหมุนสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API ใน .NET บทเรียนนี้แสดงการวาดสี่เหลี่ยมที่หมุนแล้ว
  การใช้การหมุนเมทริกซ์ การแปลงตำแหน่งและการปรับขนาดใน C#
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: การแปลงเมทริกซ์ใน Aspose.Drawing
og_description: เรียนรู้วิธีหมุนสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API ใน .NET
  บทเรียนนี้แสดงการวาดสี่เหลี่ยมที่หมุนแล้ว การใช้การหมุนเมทริกซ์ การแปลงตำแหน่งและการปรับขนาดใน
  C#
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: วิธีหมุนสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API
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
title: วิธีหมุนสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API
url: /th/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีหมุนสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API

## บทนำ

ใน **การสอนการแปลงเมทริกซ์** นี้ คุณจะได้เรียนรู้ **วิธีหมุนสี่เหลี่ยม** ด้วยคลาส `Matrix` ของ Aspose.Drawing ไม่ว่าคุณจะกำลังสร้างเครื่องมือแก้ไขไดอะแกรม, สร้างรายงานอัตโนมัติ, หรือเพิ่มเอฟเฟกต์ภาพให้กับบริการฝั่งเซิร์ฟเวอร์ การเชี่ยวชาญการแปลงเมทริกซ์เป็นสิ่งสำคัญสำหรับการผลิตผลลัพธ์ที่ดูเป็นมืออาชีพบน Windows, Linux และ macOS

## คำตอบอย่างรวดเร็ว
- **บทเรียนนี้ครอบคลุมอะไร?** แสดงวิธีหมุน, แปลและปรับขนาดสี่เหลี่ยมโดยใช้ Aspose.Drawing matrix API  
- **ต้องมีลิขสิทธิ์หรือไม่?** เวอร์ชันทดลองฟรีใช้ได้สำหรับการพัฒนา; ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์  
- **รองรับเวอร์ชัน .NET ใดบ้าง?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 และรุ่นต่อไป  
- **ใช้เวลานานเท่าไหร่ในการทำตาม?** ประมาณ 10‑15 นาทีสำหรับตัวอย่างเต็มรูปแบบ  
- **สามารถดูภาพผลลัพธ์ได้หรือไม่?** ได้ – บทเรียนจะบันทึกไฟล์ PNG ที่คุณสามารถเปิดได้ทันที  

## วิธีหมุนสี่เหลี่ยม?

โหลดบิตแมพขนาด 500 × 500 พิกเซล, สร้าง `Matrix`, หมุน 15 องศา, แล้ววาดสี่เหลี่ยม – นี่คือแกนหลักของการหมุนสี่เหลี่ยมใน Aspose.Drawing ขั้นตอนต่อไปจะพาคุณผ่านแต่ละบรรทัดของโค้ด เพื่อให้คุณคัดลอก‑วางและเห็นผลลัพธ์ทันที

## การสอนการแปลงเมทริกซ์คืออะไร?

การสอนการแปลงเมทริกซ์อธิบายวิธีใช้เมทริกซ์อาฟฟีน 3 × 3 เพื่อย้าย, หมุน, ปรับขนาด หรือเชียร์กราฟิกพื้นฐาน ใน Aspose.Drawing คลาส `Matrix` จะบรรจุการดำเนินการเหล่านี้, ทำให้ `GraphicsPath` หรือรูปร่างใด ๆ สามารถแปลงได้ด้วยอ็อบเจ็กต์เดียวที่ใช้ซ้ำได้

## ทำไมต้องใช้ Aspose.Drawing สำหรับการแปลงเมทริกซ์?

Aspose.Drawing ทำงานบน **สามระบบปฏิบัติการหลัก** (Windows, Linux, macOS) และสามารถเรนเดอร์ภาพได้ถึง **10,000 × 10,000 px** ภายใน **200 ms** ต่อการดำเนินการบนฮาร์ดแวร์เซิร์ฟเวอร์ทั่วไป ไลบรารีนี้ให้ **ความเข้ากันได้ 100 % กับ GDI+ API**, ทำให้คุณย้ายโค้ด System.Drawing ที่มีอยู่เดิมได้โดยไม่ต้องเขียนใหม่, พร้อมหลีกเลี่ยงข้อจำกัดด้านลิขสิทธิ์ที่มีผลต่อ System.Drawing.Common บนแพลตฟอร์มที่ไม่ใช่ Windows

## ข้อกำหนดเบื้องต้น

- สภาพแวดล้อมการพัฒนา C# ที่ทำงานได้ (Visual Studio, Rider หรือ VS Code)  
- ติดตั้ง Aspose.Drawing สำหรับ .NET – ดาวน์โหลดจาก **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** หรือ **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** หากคุณยังไม่ได้ดาวน์โหลด  
- ความเข้าใจพื้นฐานเกี่ยวกับบิตแมพแคนวาส, สี่เหลี่ยมและกราฟิกพาธ  

## นำเข้า namespace

คลาส `Bitmap` แสดงถึงภาพในหน่วยความจำที่คุณสามารถวาดลงไปได้  
`Graphics` ให้เมธอดการวาดสำหรับบิตแมพนั้น  
`Matrix` กำหนดการแปลงอาฟฟีนที่ใช้กับอ็อบเจ็กต์กราฟิก  

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

เนมสเปซเหล่านี้ให้คุณเข้าถึง `Bitmap`, `Graphics` และคลาส `Matrix` ที่จำเป็นสำหรับการแปลง

## คู่มือทีละขั้นตอน

ด้านล่างเป็นขั้นตอนสั้น ๆ ที่จัดเป็นลำดับเลข. แต่ละขั้นตอนมีคำอธิบายสั้น ๆ ตามด้วยโค้ดที่ต้องใช้ (โค้ดบล็อกจะคงเดิมจากบทเรียนต้นฉบับ)

### ขั้นตอนที่ 1: ตั้งค่าแคนวาส

สร้างบิตแมพที่จะทำหน้าที่เป็นพื้นผิวการวาด เราจะล้างพื้นหลังด้วยสีเทากลางเพื่อให้รูปร่างที่แปลงแล้วเด่นชัด

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **เคล็ดลับ:** การใช้ `Format32bppPArgb` จะทำให้การจัดการอัลฟ่าถูกต้องเมื่อคุณทำแอนตี้‑แอลิอาสิ่งต่อไป

### ขั้นตอนที่ 2: กำหนดสี่เหลี่ยมเดิม

สี่เหลี่ยมนี้เป็นรูปร่างพื้นฐานที่เราจะทำการแปลง พิกัดถูกเลือกให้อยู่ภายในขอบของแคนวาสอย่างเหมาะสม

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### ขั้นตอนที่ 3: หมุนสี่เหลี่ยม (วาดสี่เหลี่ยมที่หมุนแล้ว)

คลาส `Matrix` เป็นการแสดงของเมทริกซ์อาฟฟีน 3 × 3 ที่ใช้สำหรับการหมุน, ปรับขนาดและการแปล เราจะ **ใช้การหมุนเมทริกซ์** 15 องศารอบจุดกำเนิด เมธอดช่วยเหลือ `TransformPath` จะสร้าง `GraphicsPath`, ใช้เมทริกซ์ที่ให้มา, แล้ววาดรูปร่างที่แปลงแล้ว เมธอด `TransformPath` (แสดงต่อไป) รับลัมบ์ดาที่รับอินสแตนซ์ `Matrix`

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### ขั้นตอนที่ 4: แปลสี่เหลี่ยม

การแปลจะย้ายรูปร่างโดยไม่เปลี่ยนขนาดหรือทิศทาง ที่นี่เราจะเลื่อนซ้าย‑ขึ้น 250 พิกเซล

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### ขั้นตอนที่ 5: ปรับขนาดสี่เหลี่ยม (matrix scaling C#)

การปรับขนาดจะเปลี่ยนมิติของสี่เหลี่ยม ตัวคูณ `0.3f` จะลดความกว้างและความสูงลงเหลือ 30 % ของขนาดเดิม

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### ขั้นตอนที่ 6: บันทึกผลลัพธ์

สุดท้ายให้เขียนภาพที่แปลงแล้วลงดิสก์ ปรับเส้นทางให้ชี้ไปยังโฟลเดอร์ที่มีอยู่บนเครื่องของคุณ

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **หมายเหตุ:** เมธอด `TransformPath` (ที่ใช้ในขั้นตอนข้างต้น) สร้าง `GraphicsPath` จากสี่เหลี่ยม, ใช้เมทริกซ์ที่ให้, แล้ววาดรูปร่างที่แปลงแล้ว เป็นวิธีที่กระชับในการใช้ตรรกะการวาดเดียวกันซ้ำสำหรับแต่ละการแปลง  

## วิธีใช้การหมุนเมทริกซ์?

คุณใช้การหมุนเมทริกซ์โดยเรียก `matrix.Rotate(angle, MatrixOrder.Append)` โดยที่ *angle* อยู่ในหน่วยองศา เมธอดนี้จะคูณเมทริกซ์การแปลงปัจจุบันด้วยเมทริกซ์การหมุน, ทำให้การดำเนินการวาดทั้งหมดต่อจากนั้นหมุนรอบจุดกำเนิด สำหรับจุดหมุนที่ไม่ใช่จุดกำเนิด ให้แปลรูปร่างไปยังจุดหมุนที่ต้องการก่อนหมุน, แล้วแปลกลับหลังจากหมุน

## ปัญหาทั่วไปและวิธีแก้

| Issue | Solution |
|-------|----------|
| **Image appears blank** | ตรวจสอบให้แน่ใจว่าโฟลเดอร์ปลายทางมีอยู่และคุณมีสิทธิ์เขียน |
| **Transformations look off‑center** | จำไว้ว่า `Matrix.Rotate` หมุนรอบจุดกำเนิด (0,0). แปลรูปร่างไปยังจุดหมุนที่ต้องการก่อนหมุน |
| **Performance lag on large images** | ใช้ `graphics.SmoothingMode = SmoothingMode.AntiAlias;` เฉพาะเมื่อจำเป็น, และทำลายอ็อบเจ็กต์ `Graphics` อย่างรวดเร็ว |

## คำถามที่พบบ่อย

**Q: Where can I find the Aspose.Drawing documentation?**  
A: เอกสารสามารถเข้าถึงได้จาก **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**  

**Q: How do I get a temporary license for Aspose.Drawing?**  
A: รับลิขสิทธิ์ชั่วคราวจาก **[temporary license page](https://purchase.aspose.com/temporary-license/)**  

**Q: Where can I seek support or connect with the community?**  
A: เยี่ยมชมฟอรั่ม Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**  

**Q: Can I download Aspose.Drawing for .NET?**  
A: ได้, ดาวน์โหลดได้จาก **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**  

**Q: How can I purchase Aspose.Drawing?**  
A: ซื้อไลเซนส์ของคุณได้ที่ **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**  

## สรุป

คุณได้ทำการสอนการแปลงเมทริกซ์แบบเต็มรูปแบบด้วย Aspose.Drawing สำหรับ .NET แล้ว คุณรู้วิธี **วาดสี่เหลี่ยมที่หมุนแล้ว**, **ใช้การหมุนเมทริกซ์**, และทำ **matrix scaling C#** บนรูปร่างใด ๆ ลองเชื่อมต่อการแปลงหลายขั้นตอนหรือใช้จุดหมุนที่กำหนดเองเพื่อเปิดศักยภาพของเอฟเฟกต์กราฟิกที่สร้างสรรค์ยิ่งขึ้น

---

**Last Updated:** 2026-12-29  
**Tested with:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  

## บทแนะนำที่เกี่ยวข้อง

- [How to Draw Rectangle – Coordinate System Transformation (Page Transformation) using Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [How to Save PNG with Aspose.Drawing – World Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Step by Step Transformation – Coordinate Transformations](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}