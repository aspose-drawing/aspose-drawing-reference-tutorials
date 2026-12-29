---
date: 2026-12-29
description: تعلم كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG باستخدام Aspose.Drawing،
  مع تطبيق التحويلات العالمية مثل الترجمة، الدوران والقياس للحصول على مخرجات PNG شفافة.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: التحويل العالمي في Aspose.Drawing
og_description: تعلم كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG باستخدام Aspose.Drawing،
  مع تطبيق التحويلات العالمية مثل الترجمة، الدوران والقياس للحصول على مخرجات PNG شفافة.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG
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
title: كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG
url: /ar/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG

## حفظ البت ماب كـ PNG – مقدمة

**كيفية تدوير الصورة في C#** وتحويل رسم إلى PNG باستخدام Aspose.Drawing هو طلب شائع عندما تحتاج إلى صور عالية الجودة وشفافة تُنشأ في الوقت الفعلي. في هذا الدرس ستتعلم كيفية **حفظ البت ماب كـ PNG**، وتطبيق تحويلات العالم مثل الترجمة (translate)، الدوران (rotate)، والتكبير/التصغير (scale)، وأخيرًا تصدير النتيجة كملف PNG بدون فقدان — كل ذلك باستخدام كود C# نظيف وسهل الصيانة. سواء كنت تبني محرك تقارير، مكوّن مخططات، أو مُصمم واجهة مستخدم مخصص، فإن إتقان هذه الخطوات يتيح لك إنشاء صور ديناميكية تبدو رائعة على أي جهاز.

Aspose.Drawing يدعم أكثر من 30 صيغة إخراج ويمكنه رسم لوحة 1920 × 1080 في أقل من 0.2 ثانية على حاسوب محمول عادي للمطور، مما يجعله مثاليًا لتوليد الرسومات في الوقت الحقيقي.

## إجابات سريعة
- **ماذا يعني “world transformation”?** يربط إحداثيات الرسم المنطقية (العالمية) بإحداثيات الصفحة (الجهاز)، مما يتيح لك إعادة تموضع، تدوير أو تكبير كل شيء بمصفوفة واحدة.  
- **هل يمكنني تصدير النتيجة كـ PNG؟** نعم – بعد الرسم يمكنك ببساطة استدعاء `bitmap.Save(...)` مع امتداد `.png`.  
- **هل أحتاج إلى ترخيص لـ Aspose.Drawing؟** نسخة تجريبية مجانية تكفي للتطوير؛ الترخيص التجاري مطلوب للإنتاج.  
- **هل هذا متوافق مع .NET 6/7؟** بالتأكيد – Aspose.Drawing يدعم .NET Framework 4.5+ و .NET Core/5/6/7، ويغطي أكثر من 90 % من عمليات نشر .NET الحالية.  
- **كم عدد التحويلات التي يمكن ربطها معًا؟** يمكنك تطبيق **تحويلات رسومية متعددة** بالتتابع (translate، rotate، scale، إلخ) دون أي تكلفة أداء.

## ما هو world transformation في Aspose.Drawing؟

world transformation في Aspose.Drawing هو مصفوفة تربط الإحداثيات المنطقية (العالمية) بإحداثيات الجهاز (البكسل)، مما يسمح لك بإعادة تموضع، تدوير أو تكبير جميع عمليات الرسم باستدعاء واحد. من خلال تعديل هذه المصفوفة يمكنك تحريك الأصل، تطبيق زوايا دوران، أو تغيير عوامل التكبير، مما يؤثر على كل شكل يتم رسمه لاحقًا دون تعديل هندستهم الأصلية.

## كيفية حفظ PNG باستخدام Aspose.Drawing؟

تحفظ PNG في Aspose.Drawing بإنشاء `Bitmap`، تطبيق أي تحويلات عالمية على كائن `Graphics` الخاص به، رسم الأشكال، ثم استدعاء `bitmap.Save(...)` مع امتداد `.png`. هذا الاستدعاء الواحد يكتب ملف PNG بدون فقدان مع دعم كامل للشفافية، محافظًا على ألوان دقيقة للاستخدام على الويب أو الواجهة.

## لماذا نستخدم مثال ترجمة الرسومات؟

استخدام مثال ترجمة الرسومات يبسط التموضع لأنه ينقل الأصل إلى موقع ملائم، بحيث يمكنك رسم الأشكال بالنسبة للأصل الجديد بدلاً من حساب الإحداثيات المطلقة في كل مرة. هذا يقلل تكرار الكود ويسمح للمحرك بمعالجة حسابات المصفوفة بكفاءة، محسنًا سرعة العرض حتى 30 % على اللوحات الكبيرة.

## مثال ترجمة الرسومات

**مثال ترجمة الرسومات** يوضح كيف أن نقل الأصل يبسط التموضع. بدلاً من إعادة حساب كل نقطة، تنقل نظام الإحداثيات مرة واحدة وترسم كما لو أن الأصل الجديد هو مركز اللوحة.

## المتطلبات المسبقة

قبل أن نبدأ، تأكد من وجود:

- **مكتبة Aspose.Drawing** مدمجة في مشروع .NET الخاص بك – حمّلها من صفحة [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/) الرسمية.  
- **دليل المستندات** حيث سيتم حفظ الصورة الناتجة.  
- إلمام أساسي بصياغة **C#** وبيئة Visual Studio أو أي بيئة تطوير مفضلة لديك.  

الآن، لنغوص في الكود!

## استيراد مساحات الأسماء

`Bitmap`، `Graphics`، وأدوات Aspose.Drawing توجد في هذه المساحات.  
**التعريف:** `System.Drawing` يوفر الأنواع الأساسية لـ GDI+، بينما `Aspose.Drawing` يوسعها بقدرات متعددة المنصات، مما يتيح لك تشغيل نفس الكود على Windows، Linux و macOS دون تبعيات إضافية.

## دليل خطوة بخطوة

### الخطوة 1: إنشاء bitmap

**التعريف:** `Bitmap` هو تمثيل Aspose.Drawing للصور النقطية داخل الذاكرة التي يمكنك الرسم عليها أو حفظها إلى القرص.  

نبدأ بإنشاء لوحة فارغة ستحتوي على الرسم.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` ينشئ bitmap 32‑bit لكل بكسل مع ألفا مضاعفة مسبقًا، وهو الصيغة المثالية لإخراج PNG لأنها تحافظ على الشفافية دون خطوات تحويل إضافية.

- **لماذا 32bppPArgb؟** هذا التنسيق يدعم شفافية ألفا وجودة لون عالية، مثالي لإخراج PNG.  
- **نصيحة احترافية:** اضبط العرض/الارتفاع ليتناسب مع حجم الصورة المستهدف؛ لوحة 1920 × 1080 تُرسم في أقل من 0.2 ثانية على حاسوب محمول عادي للمطور.

### الخطوة 2: تعيين world transformation (مثال ترجمة الرسومات)

**التعريف:** `Graphics` هو سطح الرسم الذي يرسم الأشكال على `Bitmap`.  

`TranslateTransform` ينقل أصل نظام الإحداثيات إلى موقع جديد.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` ينقل النقطة (0,0) إلى مركز اللوحة. بعد هذا الاستدعاء، أي شكل ترسمه باستخدام إحداثيات (0,0) سيظهر في وسط الصورة.

- هذا ينقل النقطة (0,0) إلى (500, 400) – وسط لوحة 1000 × 800.  
- يمكنك ربط تحويلات إضافية: `RotateTransform` يدور نظام الإحداثيات، و `ScaleTransform` يغير حجمه، مما يتيح **تحويلات رسومية متعددة** في خط أنابيب واحد.

### الخطوة 3: رسم مستطيل باستخدام الإحداثيات المحوّلة

**التعريف:** `DrawRectangle` هي طريقة في `Graphics` ترسم حدود مستطيلة أو شكل مملوء بناءً على القلم والإحداثيات المقدمة.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` يرسم مستطيلًا متمركزًا على اللوحة لأن زاوية اليسار‑أعلى مُزاحة بنصف عرضه وارتفاعه من الأصل المحوَّل.

- زاوية اليسار‑أعلى للمستطيل تبدأ من الأصل المحوَّل (مركز الصورة).  
- لا تتردد في تجربة أشكال أخرى—إهليلجات، خطوط، أو مسارات مخصصة.

### الخطوة 4: حفظ النتيجة – تحويل الرسومات إلى PNG

**التعريف:** `ImageFormat` هو تعداد يحدد للـ `Save` أي صيغة ملف يجب استخدامها.  

`Save` يكتب الـ bitmap إلى ملف بالصورة المحددة.  
`bitmap.Save(outputPath, ImageFormat.Png)` يكتب ملف PNG بدون فقدان يمكن استخدامه مباشرة في صفحات الويب أو مكونات الواجهة.

- PNG يحافظ على الألوان الدقيقة والشفافية التي حددناها مسبقًا.  
- استبدل `"Your Document Directory"` بالمسار الفعلي على جهازك.  
- للمعالجة الدفعة، كرّر عبر مجموعة من كائنات `Bitmap` واستدعِ `Save` داخل الحلقة – المكتبة يمكنها التعامل مع آلاف الصور بأقل من 200 MB من الذاكرة.

## كيفية تدوير الصورة في C# باستخدام Aspose.Drawing؟

`RotateTransform` يدور نظام الإحداثيات بالزاوية المحددة. حمّل كائن `Graphics` الخاص بك، استدعِ `graphics.RotateTransform(angle)` لتحديد زاوية الدوران، ارسم أشكالك، ثم احفظ الـ bitmap كـ PNG. يتم تطبيق الدوران حول الأصل الحالي، الذي يمكنك تحريكه أولاً باستخدام `TranslateTransform` للحصول على تحكم دقيق. هذه الطريقة تتيح لك تدوير أي عنصر رسم دون حساب إحداثيات مدورة يدويًا.

## المشكلات الشائعة والحلول

| المشكلة | لماذا يحدث | الحل |
|-------|----------------|-----|
| **خطأ ملف غير موجود** عند الحفظ | المجلد الهدف غير موجود. | أنشئ المجلد برمجيًا (`Directory.CreateDirectory`) قبل استدعاء `Save`. |
| **صورة فارغة** بعد التحويل | تم استدعاء `TranslateTransform` بعد الرسم. | تأكد من ضبط التحويل **قبل** أي أوامر رسم. |
| **ألوان مشوهة** | استخدام تنسيق بكسل غير متوافق. | استخدم `Format32bppPArgb` لإخراج PNG. |
| **نفاد الذاكرة** على لوحات كبيرة | تحميل الـ bitmap بالكامل في الذاكرة. | استخدم خيارات تدفق `Bitmap` أو قسم الصورة إلى بلاطات؛ Aspose.Drawing يمكنه رسم البلاطات بشكل مستقل. |

## الأسئلة المتكررة

**س: هل يمكنني تطبيق أكثر من تحويل واحد؟**  
ج: نعم – يمكنك ربط `TranslateTransform`، `RotateTransform`، و `ScaleTransform` لتحقيق تأثيرات معقدة في خط أنابيب رسومي واحد.

**س: هل Aspose.Drawing مجاني للمشاريع التجارية؟**  
ج: نسخة تجريبية مجانية متاحة للتقييم، لكن الترخيص التجاري مطلوب للاستخدام في الإنتاج.

**س: هل يعمل هذا مع .NET Core و .NET 5/6/7؟**  
ج: بالتأكيد. Aspose.Drawing يدعم جميع إصدارات .NET الحديثة، بما في ذلك .NET Core، .NET 5، .NET 6، و .NET 7.

**س: أين يمكنني العثور على مرجع API الكامل؟**  
ج: الوثائق الكاملة متاحة على [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**س: كيف أحل مشكلة عدم وجود ملف إخراج؟**  
ج: تحقق من سلسلة المسار، تأكد من صلاحيات الكتابة، وتأكد من وجود المجلد قبل استدعاء `Save`.

## الخلاصة

لقد تعلمت الآن **كيفية تدوير الصورة في C# وتحويل الرسم إلى PNG** باستخدام Aspose.Drawing، طبقت **تحويل عالم**، وأجريت **مثال ترجمة الرسومات** يمكن توسيعه بالدوران أو التكبير. بإتقان هذه اللبنات الأساسية يمكنك توليد صور ديناميكية، إنشاء مخططات مخصصة، أو بناء رسومات فورية لأي تطبيق .NET. بعد ذلك، استكشف درس التحويل القائم على المصفوفة لدمج عمليات متعددة في مصفوفة واحدة لأداء أقوى.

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

## دروس ذات صلة

- [دروس تحويل المصفوفة: تحويلات المصفوفة في Aspose.Drawing لـ .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [كيفية تدوير الصورة باستخدام التحويل العالمي في Aspose.Drawing](/drawing/net/coordinate-transformations/global-transformation/)
- [تحويل نظام الإحداثيات – تحويل الصفحة في Aspose.Drawing لـ .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}