---
date: 2026-12-29
description: تعلم كيفية تدوير المستطيل باستخدام Aspose.Drawing matrix API في .NET.
  يوضح هذا الدرس كيفية رسم مستطيل مدور، وتطبيق matrix rotation، translation و scaling
  في C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: تحويلات المصفوفة في Aspose.Drawing
og_description: تعلم كيفية تدوير المستطيل باستخدام Aspose.Drawing matrix API في .NET.
  يوضح هذا الدرس كيفية رسم مستطيل مدور، وتطبيق matrix rotation، translation و scaling
  في C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: كيفية تدوير المستطيل باستخدام Aspose.Drawing matrix API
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
title: كيفية تدوير المستطيل باستخدام Aspose.Drawing matrix API
url: /ar/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تدوير المستطيل باستخدام واجهة برمجة تطبيقات مصفوفة Aspose.Drawing

## مقدمة

في هذا **درس تحويل المصفوفة** ستتعلم **كيفية تدوير المستطيل** باستخدام فئة `Matrix` في Aspose.Drawing. سواء كنت تبني محرر مخططات، أو تولد تقارير آلية، أو تضيف تأثيرات بصرية إلى خدمة على الخادم، فإن إتقان تحويلات المصفوفة أمر أساسي لإنتاج مخرجات ذات مظهر احترافي عبر Windows وLinux وmacOS.

## إجابات سريعة
- **ما الذي يغطيه هذا الدرس؟** يوضح كيفية تدوير، إزاحة وتكبير مستطيل باستخدام واجهة برمجة تطبيقات مصفوفة Aspose.Drawing.  
- **هل أحتاج إلى ترخيص؟** نسخة تجريبية مجانية تكفي للتطوير؛ يلزم ترخيص تجاري للاستخدام في الإنتاج.  
- **ما إصدارات .NET المدعومة؟** .NET Framework 4.5+، .NET Core 3.1+، .NET 5/6/7 وما بعدها.  
- **كم من الوقت سيستغرق التنفيذ؟** تقريباً 10‑15 دقيقة للمثال الكامل.  
- **هل يمكنني رؤية صورة الناتج؟** نعم – يحفظ الدرس ملف PNG يمكنك فتحه فوراً.

## كيفية تدوير المستطيل؟

حمّل صورة bitmap بحجم 500 × 500 بكسل، أنشئ `Matrix`، دوّرها 15 درجة، وارسم المستطيل – هذا هو جوهر تدوير المستطيل في Aspose.Drawing. الخطوات التالية ترشدك عبر كل سطر من الشيفرة، بحيث يمكنك النسخ واللصق ورؤية النتيجة فوراً.

## ما هو درس تحويل المصفوفة؟

يشرح درس تحويل المصفاة كيفية استخدام مصفوفة إقليدية 3 × 3 لتحريك، تدوير، تكبير أو قص الرسوميات الأولية. في Aspose.Drawing، فئة `Matrix` تغلف هذه العمليات، مما يسمح لأي `GraphicsPath` أو شكل أن يُحوَّل باستخدام كائن واحد قابل لإعادة الاستخدام.

## لماذا نستخدم Aspose.Drawing لتحويلات المصفوفة؟

Aspose.Drawing يعمل على **ثلاث أنظمة تشغيل رئيسية** (Windows، Linux، macOS) ويمكنه إنشاء صور تصل إلى **10,000 × 10,000 بكسل** في أقل من **200 مللي ثانية** لكل عملية على عتاد خادم عادي. المكتبة توفر **توافق 100 % مع API GDI+**، لذا يمكنك ترحيل شفرة System.Drawing الحالية دون إعادة كتابة المنطق، مع تجنب قيود الترخيص التي تؤثر على System.Drawing.Common على المنصات غير Windows.

## المتطلبات المسبقة

- بيئة تطوير C# تعمل (Visual Studio، Rider، أو VS Code).  
- Aspose.Drawing لـ .NET مثبت – حمّله من الموقع الرسمي **[صفحة تحميل Aspose.Drawing (الرئيسية)](https://releases.aspose.com/drawing/net/)** أو **[صفحة تحميل Aspose.Drawing (الثانوية)](https://releases.aspose.com/drawing/net/)** إذا لم تقم بتحميله بعد.  
- فهم أساسي لسطوح bitmap، المستطيلات ومسارات الرسوميات.

## استيراد مساحات الأسماء

فئة `Bitmap` تمثل صورة في الذاكرة يمكنك الرسم عليها.  
`Graphics` توفر طرق رسم لتلك الصورة.  
`Matrix` تُعرّف التحويلات الإقليدية المطبقة على كائنات الرسوميات.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

هذه المساحات تمنحك الوصول إلى `Bitmap` و`Graphics` وفئة `Matrix` اللازمة للتحويلات.

## دليل خطوة بخطوة

فيما يلي دليل مختصر مرقم. كل خطوة تتضمن شرحاً موجزاً يليه الشيفرة الدقيقة التي تحتاجها (كتل الشيفرة تبقى كما هي من الدرس الأصلي).

### الخطوة 1: إعداد القماش

أنشئ bitmap سيعمل كسطح للرسم. نقوم أيضاً بمسحه بخلفية رمادية محايدة حتى تبرز الأشكال المحوَّلة.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **نصيحة احترافية:** استخدام `Format32bppPArgb` يضمن معالجة صحيحة للشفافية عندما تطبق مضاد التعرجات لاحقاً.

### الخطوة 2: تعريف المستطيل الأصلي

هذا المستطيل هو الشكل الأساسي الذي سنحوِّله. تم اختيار إحداثياته لتظل داخل حدود القماش.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### الخطوة 3: تدوير المستطيل (رسم المستطيل المدور)

فئة `Matrix` هي تمثيل Aspose.Drawing لمصفوفة إقليدية 3 × 3 تُستخدم للتدوير، التكبير والإزاحة. الآن نطبق **تدوير المصفوفة** بزاوية 15 درجة حول الأصل. الطريقة المساعدة `TransformPath` تنشئ `GraphicsPath`، تطبق المصفوفة المعطاة، وترسم الشكل المحوَّل. الطريقة المساعدة `TransformPath` (الموضحة لاحقاً) تأخذ لامبدا تستقبل كائن `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### الخطوة 4: إزاحة المستطيل

الإزاحة تحرك الشكل دون تغيير حجمه أو اتجاهه. هنا نُحركه إلى اليسار‑أعلى بمقدار 250 بكسل.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### الخطوة 5: تحجيم المستطيل (تحجيم المصفوفة C#)

التحجيم يغيّر أبعاد المستطيل. عامل `0.3f` يقلل كل من العرض والارتفاع إلى 30 % من الحجم الأصلي.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### الخطوة 6: حفظ النتيجة

أخيراً، اكتب الصورة المحوَّلة إلى القرص. عدّل المسار ليتطابق مع مجلد موجود على جهازك.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **ملاحظة:** طريقة `TransformPath` (المستخدمة في الخطوات أعلاه) تنشئ `GraphicsPath` من المستطيل، تطبق المصفوفة المقدَّمة، وترسم الشكل المحوَّل. إنها طريقة مختصرة لإعادة استخدام منطق الرسم نفسه لكل تحويل.

## كيفية تطبيق تدوير المصفوفة؟

تطبق تدوير المصفوفة باستدعاء `matrix.Rotate(angle, MatrixOrder.Append)` حيث *angle* بالدرجات. هذه الطريقة تضرب مصفوفة التحويل الحالية بمصفوفة تدوير، مما يدور جميع عمليات الرسم اللاحقة حول الأصل. للنقاط المحورية غير الأصلية، إزاح الشكل إلى نقطة المحور المطلوبة قبل التدوير، ثم أعده إلى مكانه.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **الصورة تظهر فارغة** | تأكد من وجود دليل الإخراج وأن لديك صلاحيات الكتابة. |
| **التحويلات تبدو غير مركزة** | تذكر أن `Matrix.Rotate` يدور حول الأصل (0,0). إزاح الشكل إلى نقطة المحور المطلوبة قبل التدوير. |
| **تأخر الأداء على الصور الكبيرة** | استخدم `graphics.SmoothingMode = SmoothingMode.AntiAlias;` فقط عند الحاجة، وتأكد من التخلص من كائنات `Graphics` بسرعة. |

## الأسئلة المتكررة

**س: أين يمكنني العثور على توثيق Aspose.Drawing؟**  
ج: التوثيق متاح **[مرجع API Aspose.Drawing .NET](https://reference.aspose.com/drawing/net/)**.

**س: كيف أحصل على ترخيص مؤقت لـ Aspose.Drawing؟**  
ج: احصل على ترخيص مؤقت **[صفحة الترخيص المؤقت](https://purchase.aspose.com/temporary-license/)**.

**س: أين يمكنني طلب الدعم أو التواصل مع المجتمع؟**  
ج: زر منتدى Aspose.Drawing **[منتدى Aspose.Drawing](https://forum.aspose.com/c/drawing/44)**.

**س: هل يمكنني تحميل Aspose.Drawing لـ .NET؟**  
ج: نعم، حمّله من **[صفحة تحميل Aspose.Drawing](https://releases.aspose.com/drawing/net/)**.

**س: كيف يمكنني شراء Aspose.Drawing؟**  
ج: اشترِ الترخيص من **[صفحة شراء Aspose.Drawing](https://purchase.aspose.com/buy)**.

## الخلاصة

لقد أكملت الآن درس **تحويل المصفوفة** بالكامل باستخدام Aspose.Drawing لـ .NET. تعرفت على كيفية **رسم مستطيل مدور**، **تطبيق تدوير المصفوفة**، وإجراء **تحجيم المصفوفة C#** على أي شكل. جرّب ربط عدة تحويلات أو استخدام نقاط محورية مخصصة لاكتشاف تأثيرات رسومية إبداعية أكثر.

---

**آخر تحديث:** 2026-12-29  
**تم الاختبار مع:** Aspose.Drawing 24.11 for .NET  
**المؤلف:** Aspose  

## دروس ذات صلة

- [كيفية رسم مستطيل – تحويل نظام الإحداثيات (تحويل الصفحة) باستخدام Aspose.Drawing API لـ .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [كيفية حفظ PNG باستخدام Aspose.Drawing – تحويل العالم](/drawing/net/coordinate-transformations/world-transformation/)
- [تحويل خطوة بخطوة – تحويلات الإحداثيات](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}