---
date: 2026-12-12
description: تعلم كيفية قص الصور دفعيًا إلى PNG باستخدام Aspose.Drawing API، البديل
  متعدد المنصات لـ System.Drawing لمطوري .NET.
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: دليل قص الصور – Aspose.Drawing
og_description: تعلم كيفية قص الصور دفعيًا إلى PNG بسرعة باستخدام Aspose.Drawing،
  البديل متعدد المنصات لـ System.Drawing لمطوري .NET. اتبع التعليمات خطوة بخطوة لمعالجة
  ملفات متعددة بكفاءة.
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: كيفية قص الصور دفعيًا إلى PNG مع Aspose.Drawing لـ .NET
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
title: كيفية قص الصور دفعيًا إلى PNG باستخدام Aspose.Drawing لـ .NET
url: /ar/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية قص الصور دفعةً إلى PNG باستخدام Aspose.Drawing لـ .NET

في هذا الدليل ستتعلم **كيفية قص الصور دفعةً** إلى PNG باستخدام Aspose.Drawing، بديل حديث متعدد المنصات لـ System.Drawing. إذا كنت بحاجة إلى **قص الصورة إلى PNG** بسرعة، وبشكل موثوق، وعلى نطاق واسع في بيئة .NET، فأنت في المكان المناسب. سنستعرض الخطوات الدقيقة لتحميل صورة، وتحديد منطقة القص، وحفظ النتيجة كملف PNG — كل ذلك باستخدام Aspose.Drawing. سترى أيضًا كيف يمكنك توسيع تدفق الصورة الفردية إلى خط أنابيب **قص دفعي** كامل يمكنه **معالجة صور متعددة** في ثوانٍ.

## إجابات سريعة
- **ما المكتبة التي يجب أن أستخدمها؟** Aspose.Drawing for .NET (بديل كامل الميزات لـ System.Drawing.Common)  
- **كم يستغرق القص الأساسي؟** عادةً أقل من ثانية واحدة لصورة واحدة على معالج حديث  
- **هل يمكنني القص إلى PNG؟** نعم – احفظ الـ bitmap المقصوص كملف PNG (انظر الخطوة 6)  
- **هل أحتاج إلى ترخيص؟** النسخة التجريبية المجانية تكفي للتطوير؛ يلزم ترخيص تجاري للإنتاج  
- **هل المعالجة الدفعية ممكنة؟** بالتأكيد – ضع نفس الخطوات داخل حلقة لمعالجة ملفات متعددة في ثوانٍ  

## كيفية قص الصور دفعةً إلى PNG؟
حمّل كل ملف مصدر باستخدام `new Bitmap(path)`، أنشئ `Bitmap` فارغًا مطابقًا لمنطقة القص، وارسم المستطيل المحدد باستخدام `Graphics.DrawImage`، وأخيرًا استدعِ `Save("output.png", ImageFormat.Png)`. ضع هذه الأسطر الستة داخل حلقة `foreach` التي تتنقل عبر دليل وستحصل على حل قص دفعي كامل يعالج عشرات الصور في ثوانٍ.

## لماذا نستخدم Aspose.Drawing للقص الدفعي؟
يعمل Aspose.Drawing على **Windows وLinux وmacOS**، يعالج **صورًا بأكثر من 500 بكسل في أقل من 0.5 ثانية** على معالج خادم عادي، ويدعم **أكثر من 50 تنسيق صورة** مع الحفاظ الكامل على قناة ألفا. لأنه يلغي الاعتماد على مكتبات GDI+ الأصلية، يمكنك نشر نفس الشيفرة إلى الحاويات، أو Azure App Service، أو AWS Lambda دون مكتبات إضافية، مما يجعله مثاليًا لأنابيب الصور على نطاق واسع. لمزيد من الدعم، زر [منتدى Aspose.Drawing](https://forum.aspose.com/c/drawing/44).

## ما هو “crop image to PNG”؟
عملية `crop image to PNG` تستخرج منطقة مستطيلة من bitmap المصدر وتكتب تلك المنطقة إلى ملف PNG. يحافظ PNG على أي قناة ألفا، موفرًا ضغطًا بدون فقد، مما يجعل الصورة الناتجة مثالية للصور المصغرة، والأيقونات، وأصول واجهة المستخدم، أو أي حالة تتطلب جودة وشفافية.

## لماذا Aspose.Drawing هو بديل لـ System.Drawing؟
يعمل Aspose.Drawing كبديل جاهز للدمج بدلاً من System.Drawing من خلال تقديم توافق كامل متعدد المنصات، وإلغاء الحاجة إلى مكتبات GDI+ الأصلية. يدعم مجموعة واسعة من تنسيقات البكسل، ويوفر معالجة صور عالية الأداء، ويتضمن ميزات متقدمة مثل معالجة قناة ألفا ودعم تنسيقات واسع، مما يجعله مناسبًا لكل من التعديلات البسيطة والمعالجة الدفعية على نطاق واسع.

## المتطلبات المسبقة

قبل أن نبدأ، تأكد من أن لديك:

- **مكتبة Aspose.Drawing** مدمجة في مشروع .NET الخاص بك. يمكنك تنزيلها من [صفحة تنزيل Aspose.Drawing](https://releases.aspose.com/drawing/net/).  
- مجلد يحتوي على الصور المصدر التي تريد قصها. استبدل `"Your Document Directory"` في مقتطفات الشيفرة بالمسار الفعلي على جهازك.

## استيراد مساحات الأسماء

توفر مساحة الأسماء `System.Drawing` إمكانية الوصول إلى `Bitmap` و `Graphics` والأنواع ذات الصلة التي يوسعها Aspose.Drawing.

```csharp
using System.Drawing;
```

## دليل خطوة بخطوة

### الخطوة 1: إنشاء لوحة bitmap

`Bitmap` تمثل صورة مخزنة في الذاكرة، مما يسمح بالتلاعب على مستوى البكسل.  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

نبدأ بلوحة فارغة بحجم يكفي لاستيعاب النتيجة المقصوصة. اضبط العرض والارتفاع لتطابق أبعاد المنطقة التي تنوي استخراجها.

### الخطوة 2: إنشاء كائن Graphics

`Graphics` توفر سطح رسم لتصوير الأشكال أو النصوص أو الصور الأخرى على bitmap.  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

كائن `Graphics` يتيح لنا الرسم على اللوحة. يتحكم `InterpolationMode` في كيفية حساب قيم البكسل أثناء التحجيم أو التحويل — `NearestNeighbor` يعمل جيدًا للحواف الحادة.

### الخطوة 3: تحميل الصورة للقص

`Image` (أو `Bitmap`) يحمل ملف المصدر إلى الذاكرة، جاهزًا للتلاعب.  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

حمّل الصورة المصدر. تأكد من أن المسار يشير إلى ملف موجود؛ وإلا سيتم رمي استثناء.

### الخطوة 4: تعريف المستطيلات المصدر والوجهة

`Rectangle` يحدد منطقة مستطيلة باستخدام قيم X وY والعرض والارتفاع.  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` يخبر الـ API أي جزء من الصورة الأصلية يجب الاحتفاظ به. هنا نختار المنطقة العلوية اليسرى بحجم 50 × 40 بكسل. من خلال تعيين نفس المستطيل إلى `destinationRect`، نحافظ على المنطقة المقصوصة بحجمها الأصلي.

### الخطوة 5: تنفيذ عملية القص

`Graphics.DrawImage` ينسخ جزءًا من صورة إلى أخرى باستخدام المستطيلات المصدر والوجهة المحددة.  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

هذه هي عملية **crop image to PNG** الأساسية. تحترم الطريقة المستطيل المصدر وتكتب فقط البكسلات المحددة إلى bitmap الوجهة.

### الخطوة 6: حفظ الصورة المقصوصة (crop image to PNG)

`Bitmap.Save` يكتب الـ bitmap الموجود في الذاكرة إلى ملف باستخدام التنسيق المحدد.  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

أخيرًا، احفظ اللوحة على القرص كملف PNG. يحافظ PNG على أي قناة ألفا ويوفر جودة بدون فقد — مثالي لأصول واجهة المستخدم.

## كيفية قص الصور دفعةً في حلقة؟

تكرّر عبر كل مسار ملف باستخدام `foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))`، أعد تنفيذ الخطوات 1‑6 داخل الحلقة، واحفظ كل نتيجة في مجلد الهدف. هذا النمط يتوسع خطيًا، ويمكن موازاته باستخدام `Parallel.ForEach` للحصول على سرعة أعلى، ويعالج الصور بكفاءة وسرعة.

## المشكلات الشائعة والنصائح

- **تعارض تنسيقات البكسل** – تأكد من أن صورة المصدر وbitmap اللوحة يشتركان في تنسيق بكسل متوافق لتجنب تغير الألوان.  
- **إلغاء تخصيص كائنات GDI** – ضع `Bitmap` و`Graphics` داخل عبارات `using` أو استدعِ `Dispose()` يدويًا؛ وإلا قد تتسرب موارد غير مُدارة.  
- **أخطاء الإحداثيات** – إحداثيات المستطيل تبدأ من الصفر. اختيار مستطيل يتجاوز حدود صورة المصدر سيؤدي إلى استثناء.  

## الأسئلة المتكررة

**س: هل يمكنني قص صور بأي تنسيق باستخدام Aspose.Drawing؟**  
ج: نعم، يدعم Aspose.Drawing مجموعة واسعة من التنسيقات (PNG، JPEG، BMP، GIF، TIFF، إلخ)، لذا يمكنك قص أي نوع صورة تقريبًا.

**س: هل تتوفر خيارات قص متقدمة؟**  
ج: بالتأكيد. يمكنك دمج `GraphicsPath`، وتحويلات `Matrix`، أو استخدام فئة `ImageProcessor` لتحديدات أكثر تعقيدًا مثل القص الدائري.

**س: هل يمكنني تطبيق عمليات قص متعددة على صورة واحدة؟**  
ج: نعم. بعد القص الأول، يمكنك إعادة استخدام الـ bitmap الناتج كمصدر جديد وتكرار العملية لسلسلة من القصات المتعددة.

**س: هل Aspose.Drawing مناسب لمعالجة الصور دفعةً؟**  
ج: بالتأكيد. API الخفيف الوزن وعدم وجود تبعيات أصلية يجعله مثاليًا لمعالجة مجموعات صور كبيرة على الخوادم.

**س: كيف يمكنني الحصول على دعم للاستفسارات المتعلقة بـ Aspose.Drawing؟**  
ج: توجه إلى [منتدى Aspose.Drawing](https://forum.aspose.com/c/drawing/44) للحصول على المساعدة والتواصل مع المجتمع.

## دروس ذات صلة

- [تحميل، تحويل BMP إلى PNG وتنسيقات أخرى باستخدام Aspose.Drawing](/drawing/net/image-editing/load-save/)
- [كيفية ترخيص Aspose.Drawing لـ .NET – كيفية ترخيص aspose.drawing](/drawing/net/licensing/)
- [كيفية رسم مستطيل – تحويل نظام الإحداثيات (تحويل الصفحة) باستخدام Aspose.Drawing API لـ .NET](/drawing/net/coordinate-transformations/page-transformation/)

---

**آخر تحديث:** 2026-12-12  
**تم الاختبار مع:** Aspose.Drawing 24.11 لـ .NET  
**المؤلف:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}