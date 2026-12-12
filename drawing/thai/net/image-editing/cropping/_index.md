---
date: 2026-12-12
description: เรียนรู้วิธีการตัดภาพเป็น PNG เป็นชุดโดยใช้ Aspose.Drawing API ซึ่งเป็นทางเลือกข้ามแพลตฟอร์มของ
  System.Drawing สำหรับนักพัฒนา .NET
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: บทแนะนำการตัดภาพ – Aspose.Drawing
og_description: เรียนรู้วิธีการตัดภาพเป็น PNG อย่างรวดเร็วโดยใช้ Aspose.Drawing ซึ่งเป็นทางเลือกข้ามแพลตฟอร์มของ
  System.Drawing สำหรับนักพัฒนา .NET ทำตามขั้นตอนทีละขั้นเพื่อประมวลผลหลายไฟล์อย่างมีประสิทธิภาพ
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: วิธีการตัดภาพเป็น PNG เป็นชุดด้วย Aspose.Drawing สำหรับ .NET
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
title: วิธีการตัดภาพเป็น PNG เป็นชุดโดยใช้ Aspose.Drawing สำหรับ .NET
url: /th/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตัดภาพเป็น PNG เป็นชุดโดยใช้ Aspose.Drawing สำหรับ .NET

ในคู่มือนี้คุณจะได้เรียนรู้ **วิธีตัดภาพเป็นชุด** เป็น PNG ด้วย Aspose.Drawing ซึ่งเป็นทางเลือกสมัยใหม่แบบข้ามแพลตฟอร์มของ System.Drawing หากคุณต้องการ **ตัดภาพเป็น PNG** อย่างรวดเร็ว เชื่อถือได้ และในปริมาณมากในสภาพแวดล้อม .NET คุณมาถูกที่แล้ว เราจะอธิบายขั้นตอนที่แน่นอนในการโหลดภาพ กำหนดพื้นที่การตัด และบันทึกผลลัพธ์เป็นไฟล์ PNG — ทั้งหมดโดยใช้ Aspose.Drawing คุณจะได้เห็นวิธีขยายกระบวนการภาพเดียวให้เป็น **pipeline การตัดภาพเป็นชุด** ที่สามารถ **ประมวลผลหลายภาพ** ในไม่กี่วินาที

## คำตอบอย่างรวดเร็ว
- **ควรใช้ไลบรารีอะไร?** Aspose.Drawing for .NET (ทางเลือกเต็มรูปแบบของ System.Drawing.Common)  
- **การตัดพื้นฐานใช้เวลานานเท่าไหร่?** ปกติใช้เวลาน้อยกว่าวินาทีเดียวสำหรับภาพเดียวบน CPU สมัยใหม่  
- **ฉันสามารถตัดเป็น PNG ได้หรือไม่?** ได้ – บันทึกบิตแมพที่ตัดแล้วเป็นไฟล์ PNG (ดูขั้นตอน 6)  
- **ฉันต้องมีลิขสิทธิ์หรือไม่?** เวอร์ชันทดลองฟรีใช้ได้สำหรับการพัฒนา; ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานจริง  
- **การประมวลผลเป็นชุดเป็นไปได้หรือไม่?** แน่นอน – ห่อขั้นตอนเดียวกันในลูปเพื่อประมวลผลหลายไฟล์ในไม่กี่วินาที  

## วิธีตัดภาพเป็น PNG เป็นชุด?

โหลดไฟล์ต้นทางแต่ละไฟล์ด้วย `new Bitmap(path)` สร้าง `Bitmap` ว่างที่ตรงกันสำหรับพื้นที่การตัด วาดสี่เหลี่ยมที่เลือกโดยใช้ `Graphics.DrawImage` และสุดท้ายเรียก `Save("output.png", ImageFormat.Png)` รวมบรรทัดทั้งหกนี้ไว้ในลูป `foreach` ที่วนผ่านไดเรกทอรี คุณจะได้โซลูชันการตัดภาพเป็นชุดที่สมบูรณ์ซึ่งประมวลผลหลายสิบภาพในไม่กี่วินาที

## ทำไมต้องใช้ Aspose.Drawing สำหรับการตัดภาพเป็นชุด?

Aspose.Drawing ทำงานบน **Windows, Linux, และ macOS** ประมวลผล **ภาพที่มีพิกเซลกว่า 500 ภาพในเวลาน้อยกว่า 0.5 วินาที** บน CPU ระดับเซิร์ฟเวอร์ทั่วไป และรองรับ **รูปแบบภาพกว่า 50 รูปแบบ** พร้อมการรักษาช่องอัลฟาเต็มรูปแบบ เนื่องจากมันขจัดการพึ่งพา GDI+ แบบเนทีฟ คุณสามารถปรับใช้โค้ดเดียวกันไปยังคอนเทนเนอร์, Azure App Service หรือ AWS Lambda โดยไม่ต้องมีไลบรารีเพิ่มเติม ทำให้เหมาะสำหรับ pipeline ภาพขนาดใหญ่ สำหรับการสนับสนุนเพิ่มเติม เยี่ยมชม [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44).

## “crop image to PNG” คืออะไร?

การดำเนินการ `crop image to PNG` จะดึงส่วนสี่เหลี่ยมจากบิตแมพต้นทางและเขียนส่วนนั้นลงในไฟล์ PNG PNG จะรักษาช่องอัลฟาใด ๆ ไว้ ส่งผลให้ได้การบีบอัดแบบไม่มีการสูญเสีย ซึ่งทำให้ภาพที่ได้เหมาะสำหรับรูปย่อ, ไอคอน, สินทรัพย์ UI หรือสถานการณ์ใด ๆ ที่ **ต้องการคุณภาพและความโปร่งใส**

## ทำไม Aspose.Drawing จึงเป็นทางเลือกแทน System.Drawing?

Aspose.Drawing ทำหน้าที่เป็นการแทนที่แบบ drop‑in ของ System.Drawing โดยให้ความเข้ากันได้ข้ามแพลตฟอร์มเต็มรูปแบบ ขจัดความจำเป็น **สำหรับไลบรารี GDI+ แบบเนทีฟ** รองรับรูปแบบพิกเซลหลากหลาย ให้การจัดการภาพที่มีประสิทธิภาพสูง และรวมคุณลักษณะขั้นสูงเช่นการจัดการช่องอัลฟาและการสนับสนุนรูปแบบอย่างกว้างขวาง ทำให้เหมาะสำหรับการแก้ไขง่าย ๆ และการประมวลผลเป็นชุดขนาดใหญ่

## ข้อกำหนดเบื้องต้น

ก่อนที่เราจะเริ่ม ให้ตรวจสอบว่าคุณมี:

- **ไลบรารี Aspose.Drawing** ที่รวมไว้ในโครงการ .NET ของคุณ คุณสามารถดาวน์โหลดได้จาก [Aspose.Drawing download page](https://releases.aspose.com/drawing/net/).  
- โฟลเดอร์ที่บรรจุภาพต้นฉบับที่คุณต้องการตัด แทนที่ `"Your Document Directory"` ในโค้ดสแนปช็อตด้วยเส้นทางจริงบนเครื่องของคุณ.

## นำเข้า namespace

Namespace `System.Drawing` ให้เราเข้าถึง `Bitmap`, `Graphics` และประเภทที่เกี่ยวข้องที่ Aspose.Drawing ขยายเพิ่ม.

```csharp
using System.Drawing;
```

## คู่มือขั้นตอนต่อขั้นตอน

### ขั้นตอน 1: สร้างแคนวาส bitmap

`Bitmap` แสดงถึงภาพที่เก็บในหน่วยความจำ ทำให้สามารถจัดการระดับพิกเซลได้.  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

เราเริ่มด้วยแคนวาสเปล่า ขนาดพอที่จะบรรจุผลลัพธ์ที่ตัดแล้ว ปรับความกว้างและความสูงให้ตรงกับมิติของพื้นที่ที่คุณต้องการดึงออก.

### ขั้นตอน 2: สร้างอ็อบเจ็กต์ Graphics

`Graphics` ให้พื้นผิวการวาดสำหรับเรนเดอร์รูปทรง, ข้อความ หรือภาพอื่น ๆ ลงบน bitmap.  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

อ็อบเจ็กต์ `Graphics` ทำให้เราสามารถวาดลงบนแคนวาสได้ `InterpolationMode` ควบคุมวิธีคำนวณค่าพิกเซลระหว่างการสเกลหรือการแปลง—`NearestNeighbor` ทำงานได้ดีสำหรับขอบที่คมชัด.

### ขั้นตอน 3: โหลดภาพเพื่อทำการตัด

`Image` (หรือ `Bitmap`) โหลดไฟล์ต้นทางเข้าสู่หน่วยความจำ พร้อมสำหรับการจัดการ.  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

โหลดภาพต้นทาง ตรวจสอบให้แน่ใจว่าเส้นทางชี้ไปยังไฟล์ที่มีอยู่ มิฉะนั้นจะเกิดข้อยกเว้น.

### ขั้นตอน 4: กำหนดสี่เหลี่ยมต้นทางและปลายทาง

`Rectangle` กำหนดพื้นที่สี่เหลี่ยมโดยใช้ค่า X, Y, ความกว้าง และความสูง.  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` บอก API ว่าส่วนใดของภาพต้นฉบับที่ต้องเก็บไว้ ที่นี่เราเลือกพื้นที่ 50 × 40 พิกเซลจากมุมบนซ้าย โดยการกำหนดสี่เหลี่ยมเดียวกันให้กับ `destinationRect` เราจะเก็บส่วนที่ตัดไว้ที่ขนาดเดิม.

### ขั้นตอน 5: ทำการตัดภาพ

`Graphics.DrawImage` คัดลอกส่วนหนึ่งของภาพหนึ่งไปยังอีกภาพหนึ่งโดยใช้สี่เหลี่ยมต้นทางและปลายทางที่ระบุ.  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

นี่คือการดำเนินการ **crop image to PNG** หลัก เมธอดจะเคารพสี่เหลี่ยมต้นทางและเขียนเฉพาะพิกเซลที่เลือกไปยังบิตแมพปลายทาง.

### ขั้นตอน 6: บันทึกภาพที่ตัดแล้ว (crop image to PNG)

`Bitmap.Save` เขียนบิตแมพในหน่วยความจำลงไฟล์โดยใช้รูปแบบที่ระบุ.  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

สุดท้าย เขียนแคนวาสลงดิสก์เป็นไฟล์ PNG PNG จะรักษาช่องอัลฟาและให้คุณภาพแบบไม่มีการสูญเสีย — เหมาะสำหรับสินทรัพย์ UI.

## วิธีตัดภาพเป็นชุดในลูป?

วนซ้ำแต่ละเส้นทางไฟล์ด้วย `foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))` ทำซ้ำขั้นตอน 1‑6 ภายในลูปและเก็บผลลัพธ์แต่ละไฟล์ในโฟลเดอร์เป้าหมาย รูปแบบนี้ขยายได้เชิงเส้น สามารถทำแบบขนานด้วย `Parallel.ForEach` เพื่อความเร็วที่มากขึ้น และประมวลผลภาพอย่างมีประสิทธิภาพและรวดเร็ว.

## ข้อผิดพลาดทั่วไปและเคล็ดลับ

- **ความไม่ตรงกันของรูปแบบพิกเซล** – ตรวจสอบให้แน่ใจว่าภาพต้นทางและบิตแมพแคนวาสมีรูปแบบพิกเซลที่เข้ากันได้เพื่อหลีกเลี่ยงการเปลี่ยนสี.  
- **การจัดการออบเจ็กต์ GDI** – ห่อ `Bitmap` และ `Graphics` ด้วยคำสั่ง `using` หรือเรียก `Dispose()` ด้วยตนเอง; มิฉะนั้นอาจทำให้รั่วทรัพยากรที่ไม่ได้จัดการ.  
- **ข้อผิดพลาดของพิกัด** – พิกัดสี่เหลี่ยมเริ่มจากศูนย์ การเลือกสี่เหลี่ยมที่เกินขอบภาพต้นทางจะทำให้เกิดข้อยกเว้น.

## คำถามที่พบบ่อย

**Q: ฉันสามารถตัดภาพจากฟอร์แมตใดก็ได้โดยใช้ Aspose.Drawing ได้หรือไม่?**  
A: ใช่, Aspose.Drawing รองรับรูปแบบหลากหลาย (PNG, JPEG, BMP, GIF, TIFF ฯลฯ) ดังนั้นคุณสามารถตัดภาพได้เกือบทุกประเภท.

**Q: มีตัวเลือกการตัดขั้นสูงหรือไม่?**  
A: แน่นอน คุณสามารถรวม `GraphicsPath`, การแปลง `Matrix` หรือใช้คลาส `ImageProcessor` สำหรับการเลือกที่ซับซ้อนกว่า เช่น การตัดเป็นวงกลม.

**Q: ฉันสามารถทำการตัดหลายครั้งต่อภาพเดียวได้หรือไม่?**  
A: ได้ หลังจากการตัดครั้งแรก คุณสามารถใช้บิตแมพที่ได้เป็นแหล่งใหม่และทำซ้ำกระบวนการเพื่อเชื่อมต่อการตัดหลายครั้ง.

**Q: Aspose.Drawing เหมาะสำหรับการประมวลผลภาพเป็นชุดหรือไม่?**  
A: แน่นอน API ที่เบาและไม่มีการพึ่งพาเนทีฟทำให้มันเหมาะอย่างยิ่งสำหรับการประมวลผลคอลเลกชันภาพขนาดใหญ่บนเซิร์ฟเวอร์.

**Q: ฉันจะขอรับการสนับสนุนสำหรับคำถามที่เกี่ยวกับ Aspose.Drawing ได้อย่างไร?**  
A: ไปที่ [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) เพื่อขอความช่วยเหลือและเชื่อมต่อกับชุมชน.

## บทแนะนำที่เกี่ยวข้อง

- [โหลด, แปลง BMP เป็น PNG และรูปแบบอื่นด้วย Aspose.Drawing](/drawing/net/image-editing/load-save/)
- [วิธีลงลิขสิทธิ์ Aspose.Drawing สำหรับ .NET – วิธีลงลิขสิทธิ์ aspose.drawing](/drawing/net/licensing/)
- [วิธีวาดสี่เหลี่ยม – การแปลงระบบพิกัด (การแปลงหน้า) ด้วย Aspose.Drawing API สำหรับ .NET](/drawing/net/coordinate-transformations/page-transformation/)

**อัปเดตล่าสุด:** 2026-12-12  
**ทดสอบด้วย:** Aspose.Drawing 24.11 สำหรับ .NET  
**ผู้เขียน:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}