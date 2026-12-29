---
date: 2026-12-29
description: Aspose.Drawing'in matrix API'sini .NET'te kullanarak dikdörtgeni nasıl
  döndüreceğinizi öğrenin. Bu öğreticide, C#'ta bir döndürülmüş dikdörtgen çizimi,
  matrix rotation, translation ve scaling uygulanması gösterilmektedir.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing'de Matrix Dönüşümleri
og_description: Aspose.Drawing matrix API'sini kullanarak dikdörtgeni nasıl döndüreceğinizi
  öğrenin. Rehber, C#'ta döndürülmüş dikdörtgenler çizimi, matrix rotation, translation
  ve scaling uygulanmasını kapsar.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Aspose.Drawing matrix API kullanarak dikdörtgeni nasıl döndürürsünüz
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
title: Aspose.Drawing matrix API kullanarak dikdörtgeni nasıl döndürürsünüz
url: /tr/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing matrix API ile dikdörtgeni nasıl döndürürsünüz

## Giriş

Bu **matris dönüşüm öğreticisi** içinde Aspose.Drawing’in `Matrix` sınıfını kullanarak **dikdörtgenin nasıl döndürüleceğini** öğreneceksiniz. İster bir diyagram editörü oluşturuyor olun, otomatik raporlar üretiyor olun ya da sunucu‑tarafı bir hizmete görsel efektler ekliyor olun, matris dönüşümlerine hâkim olmak Windows, Linux ve macOS üzerinde profesyonel görünümlü çıktı üretmek için gereklidir.

## Hızlı cevaplar
- **Bu öğretici neyi kapsıyor?** Aspose.Drawing’in matris API'sını kullanarak bir dikdörtgeni döndürme, taşıma ve ölçekleme yollarını gösterir.  
- **Bir lisansa ihtiyacım var mı?** Geliştirme için ücretsiz deneme sürümü çalışır; üretim kullanımı için ticari bir lisans gereklidir.  
- **Hangi .NET sürümleri destekleniyor?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 ve sonrası.  
- **Uygulama ne kadar sürecek?** Tam örnek için yaklaşık 10‑15 dakika.  
- **Çıktı görüntüsünü görebilir miyim?** Evet – öğretici, anında açabileceğiniz bir PNG kaydeder.

## Dikdörtgeni nasıl döndürürsünüz?

500 × 500 piksel bir bitmap yükleyin, bir `Matrix` oluşturun, 15 derece döndürün ve dikdörtgeni çizin – bu, Aspose.Drawing'de bir dikdörtgeni döndürmenin özüdür. Aşağıdaki adımlar, kodun her satırını size anlatır, böylece kopyala‑yapıştır yapıp sonucu anında görebilirsiniz.

## Matris dönüşüm öğreticisi nedir?

Bir matris dönüşüm öğreticisi, 3 × 3 boyutundaki bir affine matrisi kullanarak grafik primitive'lerini taşıma, döndürme, ölçekleme veya kaydırma (shear) nasıl yapılır açıklamaktadır. Aspose.Drawing'de `Matrix` sınıfı bu işlemleri kapsüller ve herhangi bir `GraphicsPath` veya şeklin tek bir yeniden kullanılabilir nesne ile dönüştürülmesini sağlar.

## Matris dönüşümleri için Aspose.Drawing'i neden kullanmalısınız?

Aspose.Drawing **üç ana işletim sisteminde** (Windows, Linux, macOS) çalışır ve tipik sunucu donanımında her işlem için **200 ms** altında **10.000 × 10.000 px** kadar görüntüyü işleyebilir. Kütüphane **%100 GDI+ API uyumluluğu** sağlar, böylece mevcut System.Drawing kodunu mantığı yeniden yazmadan taşıyabilir, aynı zamanda Windows dışı platformlarda System.Drawing.Common'ı etkileyen lisans kısıtlamalarından kaçınabilirsiniz.

## Önkoşullar

- Çalışan bir C# geliştirme ortamı (Visual Studio, Rider veya VS Code).  
- Aspose.Drawing for .NET yüklü – henüz indirmediyseniz resmi siteden **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** veya **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** indiriniz.  
- Bitmap kanvasları, dikdörtgenler ve grafik yolları hakkında temel anlayış.

## Ad alanlarını içe aktar

`Bitmap` sınıfı, üzerine çizebileceğiniz bellek içi bir görüntüyü temsil eder.  
`Graphics` bu bitmap için çizim yöntemleri sağlar.  
`Matrix` grafik nesnelerine uygulanan affine dönüşümleri tanımlar.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Bu ad alanları, dönüşümler için gereken `Bitmap`, `Graphics` ve `Matrix` sınıflarına erişim sağlar.

## Adım adım kılavuz

Aşağıda özlü, numaralı bir yürütme bulunmaktadır. Her adım kısa bir açıklama ve ihtiyacınız olan tam kodu içerir (kod blokları orijinal öğreticiden değiştirilmemiştir).

### Adım 1: tuvali ayarla

Çizim yüzeyi olarak hizmet edecek bir bitmap oluşturun. Ayrıca, dönüştürülmüş şekillerin öne çıkması için nötr gri bir arka planla temizliyoruz.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro ipucu:** `Format32bppPArgb` kullanmak, daha sonra anti‑aliasing uyguladığınızda doğru alfa işleme garantiler.

### Adım 2: orijinal dikdörtgeni tanımla

Bu dikdörtgen, dönüştüreceğimiz temel şekildir. Koordinatları, tuval sınırları içinde kalacak şekilde seçilmiştir.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Adım 3: dikdörtgeni döndür (döndürülmüş dikdörtgeni çiz)

`Matrix` sınıfı, Aspose.Drawing'in döndürme, ölçekleme ve taşıma için kullanılan 3 × 3 affine dönüşüm matrisinin temsilidir. Şimdi, orijine göre 15 derece **matris döndürmesi uygularız**. Yardımcı metod `TransformPath`, bir `GraphicsPath` oluşturur, verilen matrisi uygular ve dönüştürülmüş şekli çizer. Yardımcı metod `TransformPath` (daha sonra gösterilir) bir `Matrix` örneği alan bir lambda alır.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Adım 4: dikdörtgeni taşı

Taşıma, şeklin boyutunu veya yönünü değiştirmeden hareket ettirir. Burada şekli sol‑yukarıya 250 piksel kaydırıyoruz.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Adım 5: dikdörtgeni ölçekle (matrix scaling C#)

Ölçekleme, dikdörtgenin boyutlarını değiştirir. `0.3f` faktörü, genişlik ve yüksekliği orijinal boyutun %30'una düşürür.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Adım 6: sonucu kaydet

Son olarak, dönüştürülmüş görüntüyü diske yazın. Yolu, makinenizde mevcut bir klasöre işaret edecek şekilde ayarlayın.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Not:** Yukarıdaki adımlarda kullanılan `TransformPath` metodu, dikdörtgenden bir `GraphicsPath` oluşturur, verilen matrisi uygular ve dönüştürülmüş şekli çizer. Her dönüşüm için aynı çizim mantığını yeniden kullanmanın kompakt bir yoludur.

## Matris döndürmesi nasıl uygulanır?

Matris döndürmesini, `matrix.Rotate(angle, MatrixOrder.Append)` çağrısı yaparak uygularsınız; burada *angle* derece cinsindendir. Bu metod, mevcut dönüşüm matrisini bir döndürme matrisiyle çarpar ve sonraki tüm çizim işlemlerini orijine göre döndürür. Orijin dışı dönme noktaları için, döndürmeden önce şekli istenen dönme noktasına taşıyın, ardından geri taşıyın.

## Yaygın sorunlar ve çözümler

| Sorun | Çözüm |
|-------|----------|
| **Görüntü boş görünüyor** | Çıktı dizininin mevcut olduğundan ve yazma izinlerinizin olduğundan emin olun. |
| **Dönüşümler merkezin dışında görünüyor** | `Matrix.Rotate`'ın orijin (0,0) etrafında döndürdüğünü unutmayın. Döndürmeden önce şekli istenen dönme noktasına taşıyın. |
| **Büyük görüntülerde performans gecikmesi** | `graphics.SmoothingMode = SmoothingMode.AntiAlias;` kodunu yalnızca gerektiğinde kullanın ve `Graphics` nesnelerini hemen serbest bırakın. |

## Sıkça sorulan sorular

**S: Aspose.Drawing belgelerini nereden bulabilirim?**  
C: Dokümantasyon **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)** adresinde mevcuttur.

**S: Aspose.Drawing için geçici bir lisans nasıl alabilirim?**  
C: **[geçici lisans sayfası](https://purchase.aspose.com/temporary-license/)** üzerinden geçici bir lisans edinin.

**S: Destek nasıl alabilirim veya toplulukla nasıl iletişime geçebilirim?**  
C: Aspose.Drawing forumunu **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)** ziyaret edin.

**S: Aspose.Drawing'i .NET için indirebilir miyim?**  
C: Evet, **[Aspose.Drawing indirme sayfasından](https://releases.aspose.com/drawing/net/)** indirebilirsiniz.

**S: Aspose.Drawing'i nasıl satın alabilirim?**  
C: Lisansınızı **[Aspose.Drawing satın alma sayfasından](https://purchase.aspose.com/buy)** satın alın.

## Sonuç

Artık Aspose.Drawing for .NET kullanarak tam bir **matris dönüşüm öğreticisini** tamamladınız. **Döndürülmüş dikdörtgen çizmeyi**, **matris döndürmesini uygulamayı** ve herhangi bir şekil üzerinde **matris ölçekleme C#** yapmayı biliyorsunuz. Birden fazla dönüşümü zincirleyerek veya özel dönme noktaları kullanarak daha yaratıcı grafik efektleri keşfedebilirsiniz.

---

**Son Güncelleme:** 2026-12-29  
**Test Edilen:** Aspose.Drawing 24.11 for .NET  
**Yazar:** Aspose  

## İlgili öğreticiler

- [Dikdörtgen Çizme – Koordinat Sistemi Dönüşümü (Sayfa Dönüşümü) Aspose.Drawing API for .NET kullanarak](/drawing/net/coordinate-transformations/page-transformation/)
- [Aspose.Drawing ile PNG Kaydetme – Dünya Dönüşümü](/drawing/net/coordinate-transformations/world-transformation/)
- [Adım Adım Dönüşüm – Koordinat Dönüşümleri](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}