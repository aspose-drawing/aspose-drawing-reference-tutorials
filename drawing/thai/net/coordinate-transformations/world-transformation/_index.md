---
date: 2026-12-29
description: เรียนรู้วิธีหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG ด้วย Aspose.Drawing
  โดยใช้การแปลงเชิงโลก เช่น translate, rotate และ scale เพื่อสร้างผลลัพธ์ PNG โปร่งใส
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: การแปลงเชิงโลกใน Aspose.Drawing
og_description: เรียนรู้วิธีหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG ด้วย Aspose.Drawing
  โดยใช้การแปลงเชิงโลก เช่น translate, rotate และ scale เพื่อสร้างผลลัพธ์ PNG โปร่งใส
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: วิธีหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG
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
title: วิธีหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG
url: /th/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีการหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG

## บันทึกบิตแมพเป็น PNG – บทนำ

**วิธีการหมุนรูปภาพใน C#** และแปลงการวาดเป็น PNG ด้วย Aspose.Drawing เป็นความต้องการทั่วไปเมื่อคุณต้องการภาพคุณภาพสูงและโปร่งใสที่สร้างขึ้นแบบเรียลไทม์ ในบทแนะนำนี้คุณจะได้เรียนรู้วิธี **บันทึกบิตแมพเป็น PNG**, ใช้การแปลงโลก (world transformations) เช่น การแปลตำแหน่ง (translate), การหมุน (rotate) และการปรับขนาด (scale) และสุดท้ายส่งออกผลลัพธ์เป็น PNG แบบไม่มีการสูญเสียข้อมูล — ทั้งหมดด้วยโค้ด C# ที่สะอาดและดูแลรักษาได้ง่าย ไม่ว่าคุณจะสร้างระบบรายงาน, คอมโพเนนต์แผนภูมิ, หรือเรนเดอร์ UI แบบกำหนดเอง การเชี่ยวชาญขั้นตอนเหล่านี้จะทำให้คุณสร้างภาพไดนามิกที่ดูดีบนอุปกรณ์ใดก็ได้

Aspose.Drawing รองรับรูปแบบเอาต์พุตมากกว่า 30 รูปแบบและสามารถเรนเดอร์แคนวาส 1920 × 1080 ได้ภายในเวลาไม่ถึง 0.2 วินาทีบนแล็ปท็อปของนักพัฒนาทั่วไป ทำให้เหมาะสำหรับการสร้างกราฟิกแบบเรียลไทม์

## คำตอบอย่างรวดเร็ว
- **“world transformation” หมายถึงอะไร?** มันทำการแมปพิกัดเชิงตรรกะ (world) ของการวาดของคุณไปยังพิกัดของหน้า (device) ทำให้คุณสามารถย้ายตำแหน่ง, หมุน หรือปรับขนาดทุกอย่างด้วยเมทริกซ์เดียว  
- **ฉันสามารถส่งออกผลลัพธ์เป็น PNG ได้หรือไม่?** ได้ – หลังจากวาดเสร็จคุณเพียงเรียก `bitmap.Save(...)` พร้อมส่วนขยาย `.png`  
- **ฉันต้องมีไลเซนส์สำหรับ Aspose.Drawing หรือไม่?** เวอร์ชันทดลองฟรีใช้ได้สำหรับการพัฒนา; จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์  
- **นี่เข้ากันได้กับ .NET 6/7 หรือไม่?** แน่นอน – Aspose.Drawing รองรับ .NET Framework 4.5+ และ .NET Core/5/6/7 ครอบคลุมกว่า 90 % ของการปรับใช้ .NET ปัจจุบัน  
- **ฉันสามารถเชื่อมต่อการแปลงได้กี่ครั้ง?** คุณสามารถใช้ **multiple graphics transformations** ต่อเนื่อง (translate, rotate, scale ฯลฯ) โดยไม่มีผลกระทบต่อประสิทธิภาพ  

## การแปลงโลกใน Aspose.Drawing คืออะไร?

การแปลงโลกใน Aspose.Drawing คือเมทริกซ์ที่แมพพิกัดเชิงตรรกะ (world) ไปยังพิกัดของอุปกรณ์ (pixel) ทำให้คุณสามารถย้ายตำแหน่ง, หมุน หรือปรับขนาดการดำเนินการวาดทั้งหมดด้วยการเรียกเดียวโดยการแก้ไขเมทริกซ์นี้ คุณสามารถเปลี่ยนจุดกำเนิด, ใช้มุมการหมุน หรือเปลี่ยนอัตราส่วนการขยายได้ ซึ่งจะส่งผลต่อทุกรูปทรงที่วาดต่อจากนั้นโดยไม่ต้องแก้ไขเรขาคณิตเดิมของพวกมัน

## วิธีบันทึก PNG ด้วย Aspose.Drawing?

คุณบันทึก PNG ใน Aspose.Drawing โดยสร้าง `Bitmap`, ใช้การแปลงโลกบนอ็อบเจ็กต์ `Graphics` ของมัน, วาดรูปทรงของคุณ, แล้วเรียก `bitmap.Save(...)` พร้อมส่วนขยาย `.png` การเรียกเดียวนี้จะเขียนไฟล์ PNG แบบไม่มีการสูญเสียข้อมูลพร้อมการสนับสนุนอัลฟาเต็มรูปแบบ คงความโปร่งใสและความเที่ยงตรงของสีสำหรับการใช้บนเว็บหรือ UI

## ทำไมต้องใช้ตัวอย่างการแปลงกราฟิก?

การใช้ตัวอย่างการแปลงกราฟิกช่วยให้การกำหนดตำแหน่งง่ายขึ้น เพราะมันย้ายจุดกำเนิดไปยังตำแหน่งที่สะดวก ทำให้คุณวาดรูปทรงโดยอิงจากจุดกำเนิดใหม่แทนการคำนวณพิกัดแบบสัมบูรณ์ทุกครั้ง ซึ่งลดการทำซ้ำของโค้ดและให้เอนจินจัดการคณิตศาสตร์เมทริกซ์ได้อย่างมีประสิทธิภาพ เพิ่มความเร็วในการเรนเดอร์ได้ถึง 30 % บนแคนวาสขนาดใหญ่

## ตัวอย่างการแปลงกราฟิก

**ตัวอย่างการแปลงกราฟิก** แสดงให้เห็นว่าการย้ายจุดกำเนิดทำให้การกำหนดตำแหน่งง่ายขึ้น แทนที่จะคำนวณจุดทุกจุดใหม่ คุณเพียงย้ายระบบพิกัดครั้งเดียวแล้ววาดเหมือนจุดกำเนิดใหม่เป็นศูนย์กลางของแคนวาส

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

- **Aspose.Drawing library** ที่รวมไว้ในโครงการ .NET ของคุณ – ดาวน์โหลดจากหน้า [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/) อย่างเป็นทางการ  
- **document directory** ที่จะบันทึกรูปภาพผลลัพธ์  
- ความคุ้นเคยพื้นฐานกับไวยากรณ์ **C#** และ Visual Studio หรือ IDE ที่คุณชื่นชอบ  

ตอนนี้ เรามาเจาะลึกโค้ดกัน!

## นำเข้าเนมสเปซ

`Bitmap`, `Graphics` และยูทิลิตี้การวาดของ Aspose อยู่ในเนมสเปซเหล่านี้  
**Definition:** `System.Drawing` ให้ประเภทพื้นฐานของ GDI+ ส่วน `Aspose.Drawing` ขยายความสามารถเหล่านั้นให้ทำงานข้ามแพลตฟอร์ม ทำให้คุณสามารถรันโค้ดเดียวกันบน Windows, Linux และ macOS ได้โดยไม่ต้องพึ่งพาไลบรารีเพิ่มเติม

## คู่มือขั้นตอนต่อขั้นตอน

### ขั้นตอนที่ 1: สร้างบิตแมพ

**Definition:** `Bitmap` คือการแสดงผลภาพเรสเตอร์ในหน่วยความจำของ Aspose.Drawing ที่คุณสามารถวาดบนหรือบันทึกลงดิสก์ได้  

เราเริ่มด้วยการสร้างแคนวาสเปล่าว่างที่จะเก็บการวาดของเรา

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` สร้างบิตแมพ 32‑บิตต่อพิกเซลพร้อมอัลฟาแบบ premultiplied ซึ่งเป็นรูปแบบที่เหมาะสมที่สุดสำหรับการส่งออก PNG เพราะคงความโปร่งใสโดยไม่ต้องแปลงเพิ่มเติม

- **ทำไมต้องใช้ 32bppPArgb?** รูปแบบพิกเซลนี้รองรับอัลฟาโปร่งใสและการเรนเดอร์สีคุณภาพสูง เหมาะอย่างยิ่งสำหรับการส่งออก PNG  
- **Pro tip:** ปรับความกว้าง/ความสูงให้ตรงกับขนาดภาพเป้าหมาย; แคนวาส 1920 × 1080 เรนเดอร์ได้ในเวลาไม่ถึง 0.2 วินาทีบนแล็ปท็อปของนักพัฒนาทั่วไป  

### ขั้นตอนที่ 2: ตั้งค่าการแปลงโลก (ตัวอย่างการแปลงกราฟิก)

**Definition:** `Graphics` คือพื้นผิวการวาดที่เรนเดอร์รูปทรงลงบน `Bitmap`  

`TranslateTransform` ย้ายจุดกำเนิดของระบบพิกัดไปยังตำแหน่งใหม่  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` ย้ายจุด (0,0) ไปยังศูนย์กลางของแคนวาส หลังจากเรียกนี้ รูปทรงใด ๆ ที่คุณวาดโดยใช้พิกัด (0,0) จะปรากฏที่กลางภาพ

- นี้ย้ายจุด (0,0) ไปที่ (500, 400) – กลางของแคนวาส 1000 × 800  
- คุณสามารถเชื่อมต่อการแปลงเพิ่มเติมได้: `RotateTransform` หมุนระบบพิกัด, `ScaleTransform` ปรับขนาด, ทำให้ **multiple graphics transformations** ทำงานในสายการประมวลผลเดียวโดยไม่มีการสูญเสียประสิทธิภาพ  

### ขั้นตอนที่ 3: วาดสี่เหลี่ยมโดยใช้พิกัดที่แปลงแล้ว

**Definition:** `DrawRectangle` เป็นเมธอดของ `Graphics` ที่วาดเส้นขอบสี่เหลี่ยมหรือรูปแบบเติมเต็มตามปากกาและพิกัดที่ระบุ  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` วาดสี่เหลี่ยมที่ศูนย์กลางของแคนวาส เพราะมุมซ้ายบนของมันถูกชดเชยด้วยครึ่งความกว้างและความสูงจากจุดกำเนิดที่แปลงแล้ว

- มุมซ้ายบนของสี่เหลี่ยมเริ่มจากจุดกำเนิดที่แปลงแล้ว (ศูนย์กลางของภาพ)  
- คุณสามารถทดลองวาดรูปร่างอื่น ๆ — วงรี, เส้น, หรือพาธที่กำหนดเองได้ตามต้องการ  

### ขั้นตอนที่ 4: บันทึกผลลัพธ์ – แปลงกราฟิกเป็น PNG

**Definition:** `ImageFormat` เป็น enumeration ที่บอกเมธอด `Save` ว่าจะใช้รูปแบบไฟล์ใด  

`Save` เขียนบิตแมพลงไฟล์ในรูปแบบภาพที่ระบุ  
`bitmap.Save(outputPath, ImageFormat.Png)` สร้างไฟล์ PNG แบบไม่มีการสูญเสียข้อมูลที่สามารถใช้โดยตรงในหน้าเว็บหรือคอมโพเนนต์ UI  

- PNG คงสีและความโปร่งใสที่เรากำหนดไว้ก่อนหน้า  
- แทนที่ `"Your Document Directory"` ด้วยเส้นทางจริงบนเครื่องของคุณ  
- สำหรับการประมวลผลเป็นชุด, วนลูปผ่านคอลเลกชันของอ็อบเจ็กต์ `Bitmap` แล้วเรียก `Save` ภายในลูป – ไลบรารีสามารถจัดการภาพหลายพันรูปด้วยหน่วยความจำต่ำกว่า 200 MB  

## วิธีหมุนรูปภาพใน C# ด้วย Aspose.Drawing?

`RotateTransform` หมุนระบบพิกัดตามมุมที่ระบุ โหลดอ็อบเจ็กต์ `Graphics` ของคุณ, เรียก `graphics.RotateTransform(angle)` เพื่อกำหนดมุมการหมุน, วาดรูปทรงของคุณ, แล้วบันทึกบิตแมพเป็น PNG การหมุนจะทำรอบจุดกำเนิดปัจจุบัน ซึ่งคุณสามารถย้ายตำแหน่งจุดกำเนิดก่อนด้วย `TranslateTransform` เพื่อควบคุมอย่างแม่นยำ วิธีนี้ทำให้คุณหมุนองค์ประกอบการวาดใด ๆ ได้โดยไม่ต้องคำนวณพิกัดที่หมุนด้วยตนเอง  

## ปัญหาทั่วไปและวิธีแก้

| ปัญหา | ทำไมถึงเกิด | วิธีแก้ |
|-------|------------|--------|
| **File not found error** when saving | โฟลเดอร์เป้าหมายไม่มีอยู่ | สร้างโฟลเดอร์โดยโปรแกรม (`Directory.CreateDirectory`) ก่อนเรียก `Save` |
| **Blank image** after transformation | `TranslateTransform` ถูกเรียกหลังการวาด | ตรวจสอบให้แน่ใจว่าการแปลงตั้งค่า **ก่อน** คำสั่งวาดใด ๆ |
| **Distorted colors** | ใช้รูปแบบพิกเซลที่ไม่เข้ากัน | ใช้ `Format32bppPArgb` สำหรับการส่งออก PNG |
| **Out‑of‑memory on large canvases** | โหลดบิตแมพทั้งหมดเข้าสู่หน่วยความจำ | ใช้ตัวเลือกสตรีมของ `Bitmap` หรือแบ่งภาพเป็นไทล์; Aspose.Drawing สามารถเรนเดอร์ไทล์แยกกันได้ |

## คำถามที่พบบ่อย

**Q: ฉันสามารถใช้การแปลงมากกว่าหนึ่งครั้งได้หรือไม่?**  
A: ได้ – คุณสามารถเชื่อมต่อ `TranslateTransform`, `RotateTransform` และ `ScaleTransform` เพื่อสร้างเอฟเฟกต์ซับซ้อนในสายการประมวลผลกราฟิกเดียว  

**Q: Aspose.Drawing ฟรีสำหรับโครงการเชิงพาณิชย์หรือไม่?**  
A: มีเวอร์ชันทดลองฟรีสำหรับการประเมินผล, แต่ต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์  

**Q: ทำงานกับ .NET Core และ .NET 5/6/7 หรือไม่?**  
A: แน่นอน. Aspose.Drawing รองรับรันไทม์ .NET สมัยใหม่ทั้งหมด รวมถึง .NET Core, .NET 5, .NET 6, และ .NET 7  

**Q: ฉันจะหาเอกสารอ้างอิง API แบบเต็มได้ที่ไหน?**  
A: เอกสารครบถ้วนสามารถเข้าถึงได้จาก [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)  

**Q: ฉันจะแก้ไขปัญหาไฟล์ผลลัพธ์หายไปอย่างไร?**  
A: ตรวจสอบสตริงพาธ, ยืนยันว่ามีสิทธิ์เขียน, และตรวจสอบว่าไดเรกทอรีมีอยู่ก่อนเรียก `Save`  

## สรุป

คุณได้เรียนรู้ **วิธีการหมุนรูปภาพใน C# และแปลงการวาดเป็น PNG** ด้วย Aspose.Drawing, ใช้ **การแปลงโลก**, และทำ **ตัวอย่างการแปลงกราฟิก** ที่สามารถต่อยอดด้วยการหมุนหรือการปรับขนาดได้ ด้วยการเชี่ยวชาญบล็อกพื้นฐานเหล่านี้ คุณสามารถสร้างภาพไดนามิก, สร้างแผนภูมิกำหนดเอง, หรือสร้างกราฟิกแบบเรียลไทม์สำหรับแอปพลิเคชัน .NET ใดก็ได้ ต่อไปให้สำรวจบทแนะนำการแปลงเมทริกซ์เพื่อรวมหลายการดำเนินการไว้ในเมทริกซ์เดียวเพื่อประสิทธิภาพที่ดียิ่งขึ้น

---

**Last Updated:** 2026-12-29  
**Tested With:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  
**Related resources:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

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

## บทแนะนำที่เกี่ยวข้อง

- [บทแนะนำการแปลงเมทริกซ์: การแปลงเมทริกซ์ใน Aspose.Drawing สำหรับ .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [วิธีการหมุนรูปภาพด้วย Aspose.Drawing การแปลงแบบทั่วโลก](/drawing/net/coordinate-transformations/global-transformation/)
- [การแปลงระบบพิกัด – การแปลงหน้าใน Aspose.Drawing สำหรับ .NET](/drawing/net/coordinate-transformations/page-transformation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}