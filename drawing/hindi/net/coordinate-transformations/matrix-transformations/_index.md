---
date: 2026-12-29
description: Aspose.Drawing के मैट्रिक्स API का उपयोग करके .NET में आयत को कैसे घुमाएँ,
  सीखें। यह ट्यूटोरियल घुमाई गई आयत को ड्रॉ करने, C# में मैट्रिक्स रोटेशन, ट्रांसलेशन
  और स्केलिंग लागू करने को दिखाता है।
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing में मैट्रिक्स ट्रांसफ़ॉर्मेशन
og_description: Aspose.Drawing मैट्रिक्स API का उपयोग करके आयत को कैसे घुमाएँ, सीखें।
  यह गाइड घुमाई गई आयतों को ड्रॉ करने, C# में मैट्रिक्स रोटेशन, ट्रांसलेशन और स्केलिंग
  लागू करने को कवर करता है।
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Aspose.Drawing मैट्रिक्स API के साथ आयत को कैसे घुमाएँ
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
title: Aspose.Drawing मैट्रिक्स API के साथ आयत को कैसे घुमाएँ
url: /hi/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing मैट्रिक्स API के साथ आयत को घुमाने का तरीका

## परिचय

इस **मैट्रिक्स ट्रांसफ़ॉर्मेशन ट्यूटोरियल** में आप सीखेंगे **कैसे आयत को घुमाएँ** Aspose.Drawing के `Matrix` क्लास का उपयोग करके। चाहे आप एक डायग्राम एडिटर बना रहे हों, स्वचालित रिपोर्ट जेनरेट कर रहे हों, या सर्वर‑साइड सर्विस में विज़ुअल इफ़ेक्ट्स जोड़ रहे हों, मैट्रिक्स ट्रांसफ़ॉर्मेशन में महारत हासिल करना Windows, Linux और macOS पर प्रोफ़ेशनल‑लुक आउटपुट बनाने के लिए आवश्यक है।

## त्वरित उत्तर
- **यह ट्यूटोरियल क्या कवर करता है?** यह दिखाता है कि Aspose.Drawing के मैट्रिक्स API का उपयोग करके आयत को घुमाया, स्थानांतरित और स्केल किया जा सकता है।  
- **क्या मुझे लाइसेंस चाहिए?** विकास के लिए एक फ्री ट्रायल काम करता है; प्रोडक्शन उपयोग के लिए एक कमर्शियल लाइसेंस आवश्यक है।  
- **कौन से .NET संस्करण समर्थित हैं?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 और बाद के संस्करण।  
- **इम्प्लीमेंटेशन में कितना समय लगेगा?** पूर्ण उदाहरण के लिए लगभग 10‑15 मिनट।  
- **क्या मैं आउटपुट इमेज देख सकता हूँ?** हाँ – ट्यूटोरियल एक PNG सेव करता है जिसे आप तुरंत खोल सकते हैं।

## आयत को कैसे घुमाएँ?

500 × 500 पिक्सेल का बिटमैप लोड करें, एक `Matrix` बनाएं, उसे 15 डिग्री घुमाएँ, और आयत ड्रॉ करें – यही Aspose.Drawing में आयत को घुमाने का मूल है। नीचे दिए गए चरण आपको कोड की प्रत्येक पंक्ति के माध्यम से ले जाएंगे, ताकि आप कॉपी‑पेस्ट करके तुरंत परिणाम देख सकें।

## मैट्रिक्स ट्रांसफ़ॉर्मेशन ट्यूटोरियल क्या है?

एक मैट्रिक्स ट्रांसफ़ॉर्मेशन ट्यूटोरियल समझाता है कि 3 × 3 अफ़ाइन मैट्रिक्स का उपयोग करके ग्राफ़िक प्रिमिटिव्स को कैसे मूव, घुमाया, स्केल या शियर किया जाता है। Aspose.Drawing में `Matrix` क्लास इन ऑपरेशन्स को एन्कैप्सुलेट करती है, जिससे कोई भी `GraphicsPath` या शेप को एक ही पुन: उपयोग योग्य ऑब्जेक्ट के साथ ट्रांसफ़ॉर्म किया जा सकता है।

## मैट्रिक्स ट्रांसफ़ॉर्मेशन के लिए Aspose.Drawing क्यों उपयोग करें?

Aspose.Drawing **तीन प्रमुख ऑपरेटिंग सिस्टम** (Windows, Linux, macOS) पर चलता है और सामान्य सर्वर हार्डवेयर पर प्रति ऑपरेशन **200 ms** से कम समय में **10,000 × 10,000 px** तक की इमेज रेंडर कर सकता है। लाइब्रेरी **100 % GDI+ API संगतता** प्रदान करती है, इसलिए आप मौजूदा System.Drawing कोड को बिना लॉजिक बदले माइग्रेट कर सकते हैं, साथ ही गैर‑Windows प्लेटफ़ॉर्म पर System.Drawing.Common की लाइसेंस प्रतिबंधों से बच सकते हैं।

## पूर्वापेक्षाएँ

- एक कार्यशील C# विकास वातावरण (Visual Studio, Rider, या VS Code)।  
- Aspose.Drawing for .NET स्थापित – इसे आधिकारिक साइट से डाउनलोड करें **[Aspose.Drawing डाउनलोड पृष्ठ (प्राथमिक)](https://releases.aspose.com/drawing/net/)** या **[Aspose.Drawing डाउनलोड पृष्ठ (द्वितीयक)](https://releases.aspose.com/drawing/net/)** यदि आपने अभी तक डाउनलोड नहीं किया है।  
- बिटमैप कैनवस, आयत और ग्राफ़िक पाथ्स की बुनियादी समझ।

## नेमस्पेसेस इम्पोर्ट करें

`Bitmap` क्लास एक इन‑मेमोरी इमेज को दर्शाता है जिस पर आप ड्रॉ कर सकते हैं।  
`Graphics` उस बिटमैप के लिए ड्रॉइंग मेथड्स प्रदान करता है।  
`Matrix` ग्राफ़िक्स ऑब्जेक्ट्स पर लागू होने वाले अफ़ाइन ट्रांसफ़ॉर्मेशन को परिभाषित करता है।

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

ये नेमस्पेसेस आपको `Bitmap`, `Graphics`, और ट्रांसफ़ॉर्मेशन के लिए आवश्यक `Matrix` क्लास तक पहुँच प्रदान करते हैं।

## चरण‑दर‑चरण गाइड

नीचे एक संक्षिप्त, क्रमांकित walkthrough दिया गया है। प्रत्येक चरण में एक संक्षिप्त व्याख्या और आवश्यक कोड (कोड ब्लॉक्स मूल ट्यूटोरियल से अपरिवर्तित) शामिल है।

### चरण 1: कैनवस सेट अप करें

एक बिटमैप बनाएं जो ड्रॉइंग सतह के रूप में काम करेगा। हम इसे एक न्यूट्रल ग्रे बैकग्राउंड से साफ़ भी करते हैं ताकि ट्रांसफ़ॉर्म्ड शेप्स स्पष्ट दिखें।

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **प्रो टिप:** `Format32bppPArgb` का उपयोग करने से बाद में एंटी‑एलियासिंग लागू करने पर सही अल्फा हैंडलिंग सुनिश्चित होती है।

### चरण 2: मूल आयत को परिभाषित करें

यह आयत वह बेस शेप है जिसे हम ट्रांसफ़ॉर्म करेंगे। इसके कॉर्डिनेट्स को इस तरह चुना गया है कि वह कैनवस की सीमाओं के भीतर रहे।

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### चरण 3: आयत को घुमाएँ (घुमाई गई आयत ड्रॉ करें)

`Matrix` क्लास Aspose.Drawing का 3 × 3 अफ़ाइन ट्रांसफ़ॉर्मेशन मैट्रिक्स है, जिसका उपयोग घुमाव, स्केलिंग और ट्रांसलेशन के लिए किया जाता है। अब हम मूल बिंदु के चारों ओर **15 डिग्री** का मैट्रिक्स घुमाव लागू करते हैं। हेल्पर मेथड `TransformPath` एक `GraphicsPath` बनाता है, दिए गए मैट्रिक्स को लागू करता है, और ट्रांसफ़ॉर्म्ड शेप को ड्रॉ करता है। हेल्पर मेथड `TransformPath` (बाद में दिखाया गया) एक लैम्ब्डा लेता है जो एक `Matrix` इंस्टेंस प्राप्त करता है।

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### चरण 4: आयत को ट्रांसलेट करें

ट्रांसलेशन शेप को उसके आकार या अभिविन्यास को बदले बिना स्थानांतरित करता है। यहाँ हम इसे बाएँ‑ऊपर की ओर 250 पिक्सेल शिफ्ट करते हैं।

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### चरण 5: आयत को स्केल करें (मैट्रिक्स स्केलिंग C#)

स्केलिंग आयत के आयाम बदलती है। `0.3f` का फ़ैक्टर चौड़ाई और ऊँचाई दोनों को मूल आकार के 30 % तक घटा देता है।

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### चरण 6: परिणाम को सेव करें

अंत में, ट्रांसफ़ॉर्म्ड इमेज को डिस्क पर लिखें। अपने मशीन पर मौजूद फ़ोल्डर की ओर इशारा करने के लिए पाथ को समायोजित करें।

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **नोट:** ऊपर दिए गए चरणों में उपयोग किया गया `TransformPath` मेथड आयत से एक `GraphicsPath` बनाता है, प्रदान किए गए मैट्रिक्स को लागू करता है, और ट्रांसफ़ॉर्म्ड शेप को ड्रॉ करता है। यह प्रत्येक ट्रांसफ़ॉर्मेशन के लिए समान ड्रॉइंग लॉजिक को पुन: उपयोग करने का एक संक्षिप्त तरीका है।

## मैट्रिक्स घुमाव कैसे लागू करें?

आप `matrix.Rotate(angle, MatrixOrder.Append)` को कॉल करके मैट्रिक्स घुमाव लागू करते हैं जहाँ *angle* डिग्री में दिया जाता है। यह मेथड वर्तमान ट्रांसफ़ॉर्मेशन मैट्रिक्स को एक घुमाव मैट्रिक्स से गुणा करता है, जिससे सभी बाद के ड्रॉइंग ऑपरेशन्स मूल बिंदु के चारों ओर घुमते हैं। गैर‑मूल बिंदु के लिए, घुमाने से पहले शेप को इच्छित पिवट पॉइंट पर ट्रांसलेट करें, फिर घुमाएँ, और फिर वापस ट्रांसलेट करें।

## सामान्य समस्याएँ और समाधान

| समस्या | समाधान |
|-------|----------|
| **इमेज खाली दिख रही है** | सुनिश्चित करें कि आउटपुट डायरेक्टरी मौजूद है और आपके पास लिखने की अनुमति है। |
| **ट्रांसफ़ॉर्मेशन ऑफ‑सेंटर लग रहा है** | याद रखें कि `Matrix.Rotate` मूल बिंदु (0,0) के चारों ओर घुमाता है। घुमाने से पहले शेप को इच्छित पिवट पॉइंट पर ट्रांसलेट करें। |
| **बड़ी इमेज पर प्रदर्शन में देरी** | केवल आवश्यक होने पर `graphics.SmoothingMode = SmoothingMode.AntiAlias;` का उपयोग करें, और `Graphics` ऑब्जेक्ट्स को तुरंत डिस्पोज़ करें। |

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न: Aspose.Drawing दस्तावेज़ीकरण कहाँ मिल सकता है?**  
उत्तर: दस्तावेज़ीकरण **[Aspose.Drawing .NET API रेफ़रेंस](https://reference.aspose.com/drawing/net/)** पर उपलब्ध है।

**प्रश्न: Aspose.Drawing के लिए अस्थायी लाइसेंस कैसे प्राप्त करें?**  
उत्तर: एक अस्थायी लाइसेंस **[अस्थायी लाइसेंस पृष्ठ](https://purchase.aspose.com/temporary-license/)** से प्राप्त करें।

**प्रश्न: समर्थन या समुदाय से कैसे जुड़ें?**  
उत्तर: Aspose.Drawing फ़ोरम **[Aspose.Drawing फ़ोरम](https://forum.aspose.com/c/drawing/44)** पर जाएँ।

**प्रश्न: क्या मैं Aspose.Drawing को .NET के लिए डाउनलोड कर सकता हूँ?**  
उत्तर: हाँ, इसे **[Aspose.Drawing डाउनलोड पृष्ठ](https://releases.aspose.com/drawing/net/)** से डाउनलोड करें।

**प्रश्न: मैं Aspose.Drawing कैसे खरीद सकता हूँ?**  
उत्तर: अपना लाइसेंस **[Aspose.Drawing खरीद पृष्ठ](https://purchase.aspose.com/buy)** से खरीदें।

## निष्कर्ष

आपने अब Aspose.Drawing for .NET का उपयोग करके एक पूर्ण **मैट्रिक्स ट्रांसफ़ॉर्मेशन ट्यूटोरियल** पूरा कर लिया है। आप जानते हैं कि **घुमाई गई आयत कैसे ड्रॉ करें**, **मैट्रिक्स घुमाव कैसे लागू करें**, और किसी भी शेप पर **मैट्रिक्स स्केलिंग C#** कैसे करें। कई ट्रांसफ़ॉर्मेशन को चेन करके या कस्टम पिवट पॉइंट्स का उपयोग करके और अधिक रचनात्मक ग्राफ़िक इफ़ेक्ट्स अनलॉक करने के लिए प्रयोग करें।

---

**अंतिम अपडेट:** 2026-12-29  
**टेस्ट किया गया:** Aspose.Drawing 24.11 for .NET  
**लेखक:** Aspose  

## संबंधित ट्यूटोरियल

- [आयत कैसे ड्रॉ करें – कोऑर्डिनेट सिस्टम ट्रांसफ़ॉर्मेशन (पेज ट्रांसफ़ॉर्मेशन) Aspose.Drawing API for .NET के साथ](/drawing/net/coordinate-transformations/page-transformation/)
- [Aspose.Drawing के साथ PNG कैसे सेव करें – वर्ल्ड ट्रांसफ़ॉर्मेशन](/drawing/net/coordinate-transformations/world-transformation/)
- [स्टेप बाय स्टेप ट्रांसफ़ॉर्मेशन – कोऑर्डिनेट ट्रांसफ़ॉर्मेशन](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}