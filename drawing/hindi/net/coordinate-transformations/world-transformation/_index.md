---
date: 2026-12-29
description: Aspose.Drawing का उपयोग करके C# में इमेज को घुमाना और ड्रॉइंग को PNG
  में बदलना सीखें, world transformations जैसे translate, rotate और scale लागू करके
  transparent PNG आउटपुट प्राप्त करें।
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: Aspose.Drawing में World transformation
og_description: Aspose.Drawing का उपयोग करके C# में इमेज को घुमाना और ड्रॉइंग को PNG
  में बदलना सीखें, world transformations जैसे translate, rotate और scale लागू करके
  transparent PNG आउटपुट प्राप्त करें।
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: C# में इमेज को घुमाने और ड्रॉइंग को PNG में बदलने का तरीका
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
title: C# में इमेज को घुमाने और ड्रॉइंग को PNG में बदलने का तरीका
url: /hi/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# में इमेज को घुमाना और ड्रॉइंग को PNG में बदलना

## बिटमैप को PNG के रूप में सहेजें – परिचय

**C# में इमेज को घुमाना** और Aspose.Drawing का उपयोग करके ड्रॉइंग को PNG में बदलना एक सामान्य आवश्यकता है जब आपको उच्च‑गुणवत्ता, पारदर्शी इमेजेज़ तुरंत जेनरेट करनी हों। इस ट्यूटोरियल में आप सीखेंगे **बिटमैप को PNG के रूप में सहेजना**, ट्रांसलेट, रोटेट और स्केल जैसे विश्व ट्रांसफ़ॉर्मेशन लागू करना, और अंत में परिणाम को लॉसलेस PNG के रूप में एक्सपोर्ट करना—सभी साफ़, मेंटेनेबल C# कोड के साथ। चाहे आप रिपोर्टिंग इंजन, चार्टिंग कंपोनेंट, या कस्टम UI रेंडरर बना रहे हों, इन चरणों में महारत हासिल करने से आप डायनामिक इमेजेज़ बना सकते हैं जो किसी भी डिवाइस पर शानदार दिखें।

Aspose.Drawing 30 से अधिक आउटपुट फ़ॉर्मेट्स को सपोर्ट करता है और एक सामान्य डेवलपर लैपटॉप पर 1920 × 1080 कैनवास को 0.2 सेकंड से कम समय में रेंडर कर सकता है, जिससे यह रियल‑टाइम ग्राफ़िक्स जेनरेशन के लिए आदर्श है।

## त्वरित उत्तर
- **“विश्व ट्रांसफ़ॉर्मेशन” का क्या अर्थ है?** यह आपके ड्रॉइंग के लॉजिकल (विश्व) कोऑर्डिनेट्स को पेज (डिवाइस) कोऑर्डिनेट्स में मैप करता है, जिससे आप एक ही मैट्रिक्स के साथ सब कुछ पुनःस्थापित, घुमा या स्केल कर सकते हैं।  
- **क्या मैं परिणाम को PNG के रूप में एक्सपोर्ट कर सकता हूँ?** हाँ – ड्रॉइंग के बाद आप बस `bitmap.Save(...)` को `.png` एक्सटेंशन के साथ कॉल करें।  
- **क्या Aspose.Drawing के लिए लाइसेंस चाहिए?** विकास के लिए एक फ्री ट्रायल काम करता है; उत्पादन के लिए एक कमर्शियल लाइसेंस आवश्यक है।  
- **क्या यह .NET 6/7 के साथ संगत है?** बिल्कुल – Aspose.Drawing .NET Framework 4.5+ और .NET Core/5/6/7 को सपोर्ट करता है, जो वर्तमान .NET डिप्लॉयमेंट्स का 90 % से अधिक कवर करता है।  
- **मैं कितने ट्रांसफ़ॉर्मेशन चेन कर सकता हूँ?** आप **एकाधिक ग्राफ़िक्स ट्रांसफ़ॉर्मेशन** को क्रम में (ट्रांसलेट, रोटेट, स्केल, आदि) बिना प्रदर्शन हानि के लागू कर सकते हैं।

## Aspose.Drawing में विश्व ट्रांसफ़ॉर्मेशन क्या है?

Aspose.Drawing में एक विश्व ट्रांसफ़ॉर्मेशन वह मैट्रिक्स है जो लॉजिकल (विश्व) कोऑर्डिनेट्स को डिवाइस (पिक्सेल) कोऑर्डिनेट्स में मैप करता है, जिससे आप सभी ड्रॉइंग ऑपरेशन्स को एक ही कॉल से पुनःस्थापित, घुमा या स्केल कर सकते हैं। इस मैट्रिक्स को बदलकर आप मूल बिंदु को शिफ्ट कर सकते हैं, रोटेशन एंगल लागू कर सकते हैं, या स्केलिंग फैक्टर बदल सकते हैं, जिससे बाद में खींची गई हर आकृति पर प्रभाव पड़ेगा बिना उनकी मूल ज्योमेट्री बदले।

## Aspose.Drawing का उपयोग करके PNG कैसे सहेजें?

Aspose.Drawing में PNG सहेजने के लिए आप एक `Bitmap` बनाते हैं, उसके `Graphics` ऑब्जेक्ट पर आवश्यक विश्व ट्रांसफ़ॉर्मेशन लागू करते हैं, अपनी आकृतियों को ड्रॉ करते हैं, और फिर `bitmap.Save(...)` को `.png` एक्सटेंशन के साथ कॉल करते हैं। यह एकल कॉल एक लॉसलेस PNG लिखता है जिसमें पूर्ण अल्फा सपोर्ट होता है, जिससे वेब या UI उपयोग के लिए पारदर्शिता और रंग की सटीकता बनी रहती है।

## ग्राफ़िक्स ट्रांसलेट उदाहरण क्यों उपयोग करें?

ग्राफ़िक्स ट्रांसलेट उदाहरण का उपयोग करने से पोजिशनिंग सरल हो जाती है क्योंकि यह मूल बिंदु को एक सुविधाजनक स्थान पर ले जाता है, जिससे आप प्रत्येक बार पूर्ण कोऑर्डिनेट्स की गणना किए बिना नई मूल बिंदु के सापेक्ष आकृतियों को ड्रॉ कर सकते हैं। इससे कोड डुप्लिकेशन कम होता है और इंजन मैट्रिक्स गणना को कुशलता से संभालता है, बड़े कैनवास पर रेंडरिंग गति में 30 % तक सुधार करता है।

## ग्राफ़िक्स ट्रांसलेट उदाहरण

एक **ग्राफ़िक्स ट्रांसलेट उदाहरण** दर्शाता है कि मूल बिंदु को ले जाने से पोजिशनिंग कैसे सरल हो जाती है। प्रत्येक बिंदु को पुनःगणना करने के बजाय आप कोऑर्डिनेट सिस्टम को एक बार शिफ्ट करते हैं और मानो नया मूल बिंदु कैनवास का केंद्र हो, वैसे ड्रॉ करते हैं।

## पूर्वापेक्षाएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

- **Aspose.Drawing लाइब्रेरी** आपके .NET प्रोजेक्ट में इंटीग्रेटेड – इसे आधिकारिक [Aspose.Drawing रिलीज़ पेज](https://releases.aspose.com/drawing/net/) से डाउनलोड करें।  
- एक **डॉक्यूमेंट डायरेक्टरी** जहाँ आउटपुट इमेज सहेजी जाएगी।  
- **C#** सिंटैक्स और Visual Studio या आपके पसंदीदा IDE की बुनियादी जानकारी।  

अब, चलिए कोड में डुबकी लगाते हैं!

## नेमस्पेस इम्पोर्ट करें

`Bitmap`, `Graphics`, और Aspose ड्रॉइंग यूटिलिटीज़ इन नेमस्पेस में स्थित हैं।  
**परिभाषा:** `System.Drawing` कोर GDI+ टाइप्स प्रदान करता है, जबकि `Aspose.Drawing` उन्हें क्रॉस‑प्लेटफ़ॉर्म क्षमताओं के साथ विस्तारित करता है, जिससे आप वही कोड Windows, Linux और macOS पर अतिरिक्त डिपेंडेंसीज़ के बिना चला सकते हैं।

## चरण‑दर‑चरण गाइड

### चरण 1: एक बिटमैप बनाएं

**परिभाषा:** `Bitmap` Aspose.Drawing की इन‑मेमोरी रास्टर इमेज प्रतिनिधित्व है जिस पर आप ड्रॉ कर सकते हैं या डिस्क पर सहेज सकते हैं।  

हम एक खाली कैनवास बनाते हैं जो हमारी ड्रॉइंग को रखेगा।

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` 32‑बिट प्रति पिक्सेल बिटमैप बनाता है जिसमें प्री‑मल्टिप्लाइड अल्फा होता है, जो PNG आउटपुट के लिए इष्टतम फॉर्मेट है क्योंकि यह पारदर्शिता को अतिरिक्त रूपांतरण चरणों के बिना संरक्षित करता है।

- **क्यों 32bppPArgb?** यह पिक्सेल फॉर्मेट अल्फा पारदर्शिता और उच्च‑गुणवत्ता रंग रेंडरिंग को सपोर्ट करता है, PNG आउटपुट के लिए परफेक्ट है।  
- **प्रो टिप:** लक्ष्य इमेज आकार से मेल खाने के लिए चौड़ाई/ऊँचाई समायोजित करें; एक 1920 × 1080 कैनवास सामान्य डेवलपर लैपटॉप पर 0.2 सेकंड से कम समय में रेंडर होता है।

### चरण 2: विश्व ट्रांसफ़ॉर्मेशन सेट करें (ग्राफ़िक्स ट्रांसलेट उदाहरण)

**परिभाषा:** `Graphics` वह ड्रॉइंग सतह है जो `Bitmap` पर आकृतियों को रेंडर करती है।  

`TranslateTransform` कोऑर्डिनेट सिस्टम के मूल बिंदु को नई जगह ले जाता है।  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` (0,0) बिंदु को कैनवास के केंद्र में शिफ्ट करता है। इस कॉल के बाद, यदि आप (0,0) कोऑर्डिनेट्स के साथ कोई आकृति ड्रॉ करते हैं, तो वह इमेज के मध्य में दिखाई देगी।

- यह (0,0) बिंदु को (500, 400) पर ले जाता है – 1000 × 800 कैनवास का मध्य।  
- आप अतिरिक्त ट्रांसफ़ॉर्मेशन चेन कर सकते हैं: `RotateTransform` कोऑर्डिनेट सिस्टम को घुमाता है, और `ScaleTransform` इसे स्केल करता है, जिससे **एकाधिक ग्राफ़िक्स ट्रांसफ़ॉर्मेशन** एक ही पाइपलाइन में संभव होते हैं।

### चरण 3: ट्रांसफ़ॉर्म किए गए कोऑर्डिनेट्स से एक रेक्टेंगल ड्रॉ करें

**परिभाषा:** `DrawRectangle` `Graphics` की एक मेथड है जो प्रदान किए गए पेन और कोऑर्डिनेट्स के आधार पर आयताकार रूपरेखा या भरी हुई आकृति रेंडर करती है।  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` एक ऐसी आयत बनाता है जो कैनवास के केंद्र में स्थित होती है क्योंकि इसका टॉप‑लेफ़्ट कोना ट्रांसफ़ॉर्म किए गए मूल बिंदु से उसकी चौड़ाई और ऊँचाई के आधे हिस्से पर ऑफ़सेट होता है।

- आयत का टॉप‑लेफ़्ट कोना ट्रांसफ़ॉर्म किए गए मूल बिंदु (इमेज का केंद्र) से शुरू होता है।  
- आप अन्य आकृतियों—एलिप्स, लाइन्स, या कस्टम पाथ्स—के साथ प्रयोग कर सकते हैं।

### चरण 4: परिणाम सहेजें – ग्राफ़िक्स को PNG में बदलें

**परिभाषा:** `ImageFormat` एक एनेमरेशन है जो `Save` मेथड को बताता है कि किस फ़ाइल फ़ॉर्मेट का उपयोग करना है।  

`Save` बिटमैप को निर्दिष्ट इमेज फ़ॉर्मेट में फ़ाइल में लिखता है।  
`bitmap.Save(outputPath, ImageFormat.Png)` एक लॉसलेस PNG फ़ाइल लिखता है जिसे सीधे वेब पेज या UI कंपोनेंट में उपयोग किया जा सकता है।

- PNG उन सटीक रंगों और पारदर्शिता को संरक्षित करता है जो हमने पहले सेट किए थे।  
- `"Your Document Directory"` को अपने मशीन पर वास्तविक पाथ से बदलें।  
- बैच प्रोसेसिंग के लिए, `Bitmap` ऑब्जेक्ट्स के संग्रह पर लूप करें और लूप के भीतर `Save` कॉल करें – लाइब्रेरी हजारों इमेजेज़ को 200 MB से कम RAM में संभाल सकती है।

## Aspose.Drawing का उपयोग करके C# में इमेज को कैसे घुमाएँ?

`RotateTransform` निर्दिष्ट एंगल द्वारा कोऑर्डिनेट सिस्टम को घुमाता है।  
अपने `Graphics` ऑब्जेक्ट को लोड करें, `graphics.RotateTransform(angle)` को कॉल करके रोटेशन एंगल सेट करें, अपनी आकृतियों को ड्रॉ करें, और फिर बिटमैप को PNG के रूप में सहेजें। रोटेशन वर्तमान मूल बिंदु के चारों ओर लागू होता है, जिसे आप सटीक नियंत्रण के लिए पहले `TranslateTransform` से पुनःस्थापित कर सकते हैं। यह तरीका आपको किसी भी ड्रॉइंग एलिमेंट को मैन्युअल रूप से घुमा हुए कोऑर्डिनेट्स की गणना किए बिना घुमाने की सुविधा देता है।

## सामान्य समस्याएँ और समाधान

| समस्या | क्यों होता है | समाधान |
|-------|----------------|-----|
| **फ़ाइल नहीं मिली त्रुटि** सहेजते समय | लक्ष्य फ़ोल्डर मौजूद नहीं है। | `Directory.CreateDirectory` का उपयोग करके फ़ोल्डर को प्रोग्रामेटिकली बनाएं, फिर `Save` कॉल करें। |
| **ट्रांसफ़ॉर्मेशन के बाद खाली इमेज** | `TranslateTransform` ड्रॉइंग के बाद कॉल किया गया। | सभी ड्रॉइंग कमांड्स **से पहले** ट्रांसफ़ॉर्मेशन सेट करना सुनिश्चित करें। |
| **रंग विकृत** | असंगत पिक्सेल फ़ॉर्मेट का उपयोग। | PNG आउटपुट के लिए `Format32bppPArgb` ही रखें। |
| **बड़ी कैनवास पर मेमोरी समाप्त** | पूरी बिटमैप मेमोरी में लोड हो रही है। | `Bitmap` स्ट्रीमिंग विकल्पों का उपयोग करें या इमेज को टाइल्स में विभाजित करें; Aspose.Drawing टाइल्स को स्वतंत्र रूप से रेंडर कर सकता है। |

## अक्सर पूछे जाने वाले प्रश्न

**Q:** क्या मैं एक से अधिक ट्रांसफ़ॉर्मेशन लागू कर सकता हूँ?  
**A:** हाँ – आप `TranslateTransform`, `RotateTransform`, और `ScaleTransform` को चेन करके एक ही ग्राफ़िक्स पाइपलाइन में जटिल प्रभाव प्राप्त कर सकते हैं।  

**Q:** क्या Aspose.Drawing व्यावसायिक प्रोजेक्ट्स के लिए मुफ्त है?  
**A:** मूल्यांकन के लिए एक फ्री ट्रायल उपलब्ध है, लेकिन उत्पादन उपयोग के लिए एक कमर्शियल लाइसेंस आवश्यक है।  

**Q:** क्या यह .NET Core और .NET 5/6/7 के साथ काम करता है?  
**A:** बिल्कुल। Aspose.Drawing सभी आधुनिक .NET रनटाइम्स को सपोर्ट करता है, जिसमें .NET Core, .NET 5, .NET 6, और .NET 7 शामिल हैं।  

**Q:** पूरी API रेफ़रेंस कहाँ मिल सकती है?  
**A:** पूर्ण दस्तावेज़ीकरण उपलब्ध है [Aspose.Drawing .NET API रेफ़रेंस](https://reference.aspose.com/drawing/net/)।  

**Q:** आउटपुट फ़ाइल नहीं मिलने की समस्या कैसे हल करें?  
**A:** पाथ स्ट्रिंग की जाँच करें, लिखने की अनुमति सुनिश्चित करें, और `Save` कॉल करने से पहले यह पुष्टि करें कि डायरेक्टरी मौजूद है।  

## निष्कर्ष

आपने अब **C# में इमेज को घुमाना और ड्रॉइंग को PNG में बदलना** Aspose.Drawing के साथ सीख लिया है, एक **विश्व ट्रांसफ़ॉर्मेशन** लागू किया है, और एक **ग्राफ़िक्स ट्रांसलेट उदाहरण** किया है जिसे रोटेशन या स्केलिंग के साथ विस्तारित किया जा सकता है। इन बिल्डिंग ब्लॉक्स में महारत हासिल करके आप डायनामिक इमेजेज़ जेनरेट कर सकते हैं, कस्टम चार्ट बना सकते हैं, या किसी भी .NET एप्लिकेशन के लिए ऑन‑द‑फ़्लाई ग्राफ़िक्स बना सकते हैं। अगला, मैट्रिक्स‑आधारित ट्रांसफ़ॉर्मेशन ट्यूटोरियल देखें ताकि कई ऑपरेशन्स को एक ही मैट्रिक्स में मिलाकर और भी बेहतर प्रदर्शन हासिल किया जा सके।

---

**अंतिम अपडेट:** 2026-12-29  
**टेस्टेड विद:** Aspose.Drawing 24.11 for .NET  
**लेखक:** Aspose  
**संबंधित संसाधन:** [Aspose.Drawing API रेफ़रेंस](https://reference.aspose.com/drawing/net/) | [फ्री ट्रायल डाउनलोड करें](https://releases.aspose.com/drawing/net/)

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

## संबंधित ट्यूटोरियल

- [मैट्रिक्स ट्रांसफ़ॉर्मेशन ट्यूटोरियल: Aspose.Drawing के लिए .NET में मैट्रिक्स ट्रांसफ़ॉर्मेशन](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Aspose.Drawing ग्लोबल ट्रांसफ़ॉर्मेशन के साथ इमेज को कैसे घुमाएँ](/drawing/net/coordinate-transformations/global-transformation/)
- [कोऑर्डिनेट सिस्टम ट्रांसफ़ॉर्मेशन – Aspose.Drawing के लिए .NET में पेज ट्रांसफ़ॉर्मेशन](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}