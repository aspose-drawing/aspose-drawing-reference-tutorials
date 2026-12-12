---
date: 2026-12-12
description: Aspose.Drawing API का उपयोग करके PNG में छवियों को बैच में क्रॉप करना
  सीखें, जो .NET डेवलपर्स के लिए System.Drawing का क्रॉस‑प्लेटफ़ॉर्म विकल्प है।
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: छवि क्रॉपिंग ट्यूटोरियल – Aspose.Drawing
og_description: Aspose.Drawing का उपयोग करके PNG में छवियों को तेज़ी से बैच में क्रॉप
  करना सीखें, जो .NET डेवलपर्स के लिए System.Drawing का क्रॉस‑प्लेटफ़ॉर्म विकल्प है।
  कई फ़ाइलों को कुशलतापूर्वक प्रोसेस करने के लिए चरण‑बद्ध निर्देशों का पालन करें।
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: Aspose.Drawing for .NET के साथ PNG में छवियों को बैच में कैसे क्रॉप करें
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
title: Aspose.Drawing for .NET का उपयोग करके PNG में छवियों को बैच में कैसे क्रॉप
  करें
url: /hi/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing for .NET का उपयोग करके PNG में छवियों को बैच में क्रॉप कैसे करें

इस गाइड में आप Aspose.Drawing का उपयोग करके PNG में छवियों को बैच में क्रॉप करना सीखेंगे, जो System.Drawing का एक आधुनिक क्रॉस‑प्लेटफ़ॉर्म विकल्प है। यदि आपको .NET वातावरण में तेज़, विश्वसनीय और बड़े पैमाने पर **छवि को PNG में क्रॉप करें** की आवश्यकता है, तो आप सही जगह पर हैं। हम आपको छवि लोड करने, क्रॉप क्षेत्र निर्धारित करने, और परिणाम को PNG फ़ाइल के रूप में सहेजने के सटीक चरणों से परिचित कराएंगे—सभी Aspose.Drawing का उपयोग करके। आप यह भी देखेंगे कि कैसे एकल‑छवि प्रवाह को पूर्ण **बैच क्रॉप** पाइपलाइन में विस्तारित किया जा सकता है जो सेकंड में **कई छवियों** को प्रोसेस कर सके।

## त्वरित उत्तर
- **मैं कौनसी लाइब्रेरी उपयोग करूँ?** Aspose.Drawing for .NET (System.Drawing.Common का पूर्ण‑विशेषताओं वाला विकल्प)  
- **बेसिक क्रॉप में कितना समय लगता है?** आधुनिक CPU पर एकल छवि के लिए आमतौर पर एक सेकंड से कम  
- **क्या मैं PNG में क्रॉप कर सकता हूँ?** हाँ – क्रॉप किए गए बिटमैप को PNG फ़ाइल के रूप में सहेजें (Step 6 देखें)  
- **क्या मुझे लाइसेंस चाहिए?** विकास के लिए एक मुफ्त ट्रायल काम करता है; उत्पादन के लिए एक व्यावसायिक लाइसेंस आवश्यक है  
- **क्या बैच प्रोसेसिंग संभव है?** बिल्कुल – समान चरणों को लूप में लपेटें ताकि कई फ़ाइलों को सेकंड में प्रोसेस किया जा सके  

## PNG में छवियों को बैच में क्रॉप कैसे करें?

प्रत्येक स्रोत फ़ाइल को `new Bitmap(path)` से लोड करें, क्रॉप क्षेत्र के लिए एक समान खाली `Bitmap` बनाएं, चयनित आयत को `Graphics.DrawImage` से ड्रॉ करें, और अंत में `Save("output.png", ImageFormat.Png)` को कॉल करें। इन छह लाइनों को एक `foreach` लूप में लपेटें जो किसी डायरेक्टरी पर इटररेट करता है और आपके पास एक पूर्ण बैच‑क्रॉप समाधान होगा जो सेकंड में दर्जनों छवियों को प्रोसेस करता है।

## बैच क्रॉपिंग के लिए Aspose.Drawing का उपयोग क्यों करें?

Aspose.Drawing **Windows, Linux, और macOS** पर चलता है, सामान्य सर्वर‑क्लास CPU पर **0.5 सेकंड से कम समय में 500‑प्लस‑पिक्सेल छवियों** को प्रोसेस करता है, और **50+ इमेज फ़ॉर्मैट** को पूर्ण अल्फा‑चैनल संरक्षण के साथ सपोर्ट करता है। क्योंकि यह मूल GDI+ निर्भरताओं को समाप्त करता है, आप समान कोड को कंटेनरों, Azure App Service, या AWS Lambda पर अतिरिक्त लाइब्रेरीज़ के बिना डिप्लॉय कर सकते हैं, जिससे यह बड़े‑पैमाने पर इमेज पाइपलाइन के लिए आदर्श बन जाता है। अधिक सहायता के लिए, [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) पर जाएँ।

## “crop image to PNG” क्या है?

`crop image to PNG` ऑपरेशन स्रोत बिटमैप से एक आयताकार क्षेत्र निकालता है और उसे PNG फ़ाइल में लिखता है। PNG किसी भी अल्फा चैनल को संरक्षित रखता है, लॉसलैस कम्प्रेशन प्रदान करता है, जिससे परिणामी छवि थंबनेल, आइकन, UI एसेट्स, या किसी भी स्थिति में आदर्श बनती है जहाँ गुणवत्ता और पारदर्शिता आवश्यक होती है।

## Aspose.Drawing, System.Drawing का विकल्प क्यों है?

Aspose.Drawing System.Drawing के लिए एक ड्रॉप‑इन रिप्लेसमेंट के रूप में कार्य करता है, पूरी क्रॉस‑प्लेटफ़ॉर्म संगतता प्रदान करके, मूल GDI+ लाइब्रेरीज़ की आवश्यकता को समाप्त करता है। यह विभिन्न पिक्सेल फ़ॉर्मैट्स को सपोर्ट करता है, उच्च‑प्रदर्शन इमेज मैनीपुलेशन प्रदान करता है, और उन्नत सुविधाएँ जैसे अल्फा‑चैनल हैंडलिंग और व्यापक फ़ॉर्मैट सपोर्ट शामिल करता है, जिससे यह सरल संपादन और बड़े‑पैमाने पर बैच प्रोसेसिंग दोनों के लिए उपयुक्त है।

## पूर्वापेक्षाएँ

Before we dive in, make sure you have:

- **Aspose.Drawing लाइब्रेरी** को अपने .NET प्रोजेक्ट में एकीकृत करें। आप इसे [Aspose.Drawing download page](https://releases.aspose.com/drawing/net/) से डाउनलोड कर सकते हैं।  
- एक फ़ोल्डर जिसमें वे स्रोत छवियाँ हों जिन्हें आप क्रॉप करना चाहते हैं। कोड स्निपेट्स में `"Your Document Directory"` को अपने मशीन पर वास्तविक पथ से बदलें।

## नेमस्पेस इम्पोर्ट करें

`System.Drawing` नेमस्पेस हमें `Bitmap`, `Graphics`, और संबंधित टाइप्स तक पहुँच देता है जिन्हें Aspose.Drawing विस्तारित करता है।

```csharp
using System.Drawing;
```

## स्टेप‑बाय‑स्टेप गाइड

### स्टेप 1: एक बिटमैप कैनवास बनाएं

`Bitmap` मेमोरी में संग्रहीत एक छवि का प्रतिनिधित्व करता है, जो पिक्सेल‑स्तर की हेरफेर की अनुमति देता है।  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

हम एक खाली कैनवास से शुरू करते हैं जिसका आकार क्रॉप किए गए परिणाम को रखने के लिए है। चौड़ाई और ऊँचाई को उस क्षेत्र के आयामों से मिलाने के लिए समायोजित करें जिसे आप निकालने की योजना बना रहे हैं।

### स्टेप 2: एक ग्राफ़िक्स ऑब्जेक्ट बनाएं

`Graphics` बिटमैप पर आकार, टेक्स्ट या अन्य छवियों को रेंडर करने के लिए एक ड्रॉइंग सतह प्रदान करता है।  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

एक `Graphics` ऑब्जेक्ट हमें कैनवास पर ड्रॉ करने देता है। `InterpolationMode` स्केलिंग या ट्रांसफ़ॉर्मेशन के दौरान पिक्सेल मानों की गणना को नियंत्रित करता है—`NearestNeighbor` तेज़ किनारों के लिए अच्छा काम करता है।

### स्टेप 3: क्रॉप करने के लिए छवि लोड करें

`Image` (या `Bitmap`) स्रोत फ़ाइल को मेमोरी में लोड करता है, जो हेरफेर के लिए तैयार है।  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

स्रोत छवि लोड करें। सुनिश्चित करें कि पाथ एक मौजूदा फ़ाइल की ओर इशारा करता है; अन्यथा एक अपवाद फेंका जाएगा।

### स्टेप 4: स्रोत और लक्ष्य आयतें परिभाषित करें

`Rectangle` X, Y, चौड़ाई, और ऊँचाई मानों का उपयोग करके एक आयताकार क्षेत्र को परिभाषित करता है।  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` API को बताता है कि मूल छवि का कौन सा भाग रखना है। यहाँ हम शीर्ष‑बाएँ 50 × 40 पिक्सेल क्षेत्र चुनते हैं। वही आयत `destinationRect` को असाइन करके, हम क्रॉप किए गए क्षेत्र को उसके मूल आकार में रखते हैं।

### स्टेप 5: क्रॉप ऑपरेशन करें

`Graphics.DrawImage` निर्दिष्ट स्रोत और लक्ष्य आयतों का उपयोग करके एक छवि के हिस्से को दूसरी छवि पर कॉपी करता है।  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

यह मुख्य **crop image to PNG** ऑपरेशन है। यह मेथड स्रोत आयत का सम्मान करता है और केवल चयनित पिक्सेल को लक्ष्य बिटमैप में लिखता है।

### स्टेप 6: क्रॉप की गई छवि सहेजें (crop image to PNG)

`Bitmap.Save` इन‑मेमोरी बिटमैप को निर्दिष्ट फ़ॉर्मेट का उपयोग करके फ़ाइल में लिखता है।  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

अंत में, कैनवास को डिस्क पर PNG फ़ाइल के रूप में लिखें। PNG किसी भी अल्फा चैनल को संरक्षित रखता है और लॉसलैस क्वालिटी प्रदान करता है—UI एसेट्स के लिए आदर्श।

## लूप में छवियों को बैच में क्रॉप कैसे करें?

`foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))` के साथ प्रत्येक फ़ाइल पाथ पर इटररेट करें, लूप के अंदर स्टेप 1‑6 दोहराएँ, और प्रत्येक परिणाम को लक्ष्य फ़ोल्डर में सहेजें। यह पैटर्न रैखिक रूप से स्केल करता है, `Parallel.ForEach` के साथ समानांतर किया जा सकता है जिससे थ्रूपुट और तेज़ हो जाता है, और छवियों को कुशलतापूर्वक और शीघ्रता से प्रोसेस करता है।

## सामान्य समस्याएँ और टिप्स

- **Pixel format mismatches** – सुनिश्चित करें कि स्रोत छवि और कैनवास बिटमैप एक संगत पिक्सेल फ़ॉर्मेट साझा करते हों ताकि रंग परिवर्तन न हो।  
- **Disposal of GDI objects** – `Bitmap` और `Graphics` को `using` स्टेटमेंट्स में लपेटें या मैन्युअली `Dispose()` कॉल करें; अन्यथा आप अनमैनेज्ड रिसोर्सेज़ लीक कर सकते हैं।  
- **Coordinate errors** – आयत के निर्देशांक शून्य‑आधारित होते हैं। ऐसी आयत चुनना जो स्रोत छवि की सीमा से बाहर हो, एक अपवाद उत्पन्न करेगा।  

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न: क्या मैं Aspose.Drawing का उपयोग करके किसी भी फ़ॉर्मेट की छवियों को क्रॉप कर सकता हूँ?**  
**उत्तर:** हाँ, Aspose.Drawing विभिन्न फ़ॉर्मेट्स (PNG, JPEG, BMP, GIF, TIFF, आदि) को सपोर्ट करता है, इसलिए आप लगभग किसी भी छवि प्रकार को क्रॉप कर सकते हैं।

**प्रश्न: क्या उन्नत क्रॉपिंग विकल्प उपलब्ध हैं?**  
**उत्तर:** बिल्कुल। आप `GraphicsPath`, `Matrix` ट्रांसफ़ॉर्मेशन को संयोजित कर सकते हैं, या अधिक जटिल चयन जैसे सर्कुलर क्रॉप के लिए `ImageProcessor` क्लास का उपयोग कर सकते हैं।

**प्रश्न: क्या मैं एक ही छवि पर कई क्रॉप ऑपरेशन्स लागू कर सकता हूँ?**  
**उत्तर:** हाँ। पहले क्रॉप के बाद, आप परिणामस्वरूप बिटमैप को नए स्रोत के रूप में पुनः उपयोग कर सकते हैं और प्रक्रिया को दोहराकर कई क्रॉप्स को चेन कर सकते हैं।

**प्रश्न: क्या Aspose.Drawing बैच इमेज प्रोसेसिंग के लिए उपयुक्त है?**  
**उत्तर:** बिल्कुल। इसका हल्का API और मूल निर्भरताओं की कमी इसे सर्वरों पर बड़ी इमेज कलेक्शन को प्रोसेस करने के लिए उत्तम बनाती है।

**प्रश्न: Aspose.Drawing‑से संबंधित प्रश्नों के लिए मैं समर्थन कैसे प्राप्त कर सकता हूँ?**  
**उत्तर:** सहायता प्राप्त करने और समुदाय से जुड़ने के लिए [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) पर जाएँ।

## संबंधित ट्यूटोरियल

- [Aspose.Drawing के साथ BMP को PNG और अन्य फ़ॉर्मेट में लोड और कन्वर्ट करें](/drawing/net/image-editing/load-save/)
- [.NET के लिए Aspose.Drawing को लाइसेंस कैसे करें – aspose.drawing को लाइसेंस करने का तरीका](/drawing/net/licensing/)
- [Aspose.Drawing API for .NET का उपयोग करके आयत बनाना – कोऑर्डिनेट सिस्टम ट्रांसफ़ॉर्मेशन (पेज ट्रांसफ़ॉर्मेशन)](/drawing/net/coordinate-transformations/page-transformation/)

---

**अंतिम अपडेट:** 2026-12-12  
**परीक्षित संस्करण:** Aspose.Drawing 24.11 for .NET  
**लेखक:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}