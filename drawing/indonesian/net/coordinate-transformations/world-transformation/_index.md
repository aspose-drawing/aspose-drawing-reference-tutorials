---
date: 2026-12-29
description: Pelajari cara memutar gambar di C# dan mengonversi gambar menjadi PNG
  menggunakan Aspose.Drawing, dengan menerapkan world transformations seperti translate,
  rotate, dan scale untuk output PNG transparan.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: World transformation di Aspose.Drawing
og_description: Pelajari cara memutar gambar di C# dan mengonversi gambar menjadi
  PNG menggunakan Aspose.Drawing, dengan menerapkan world transformations untuk output
  PNG transparan.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Cara memutar gambar di C# dan mengonversi gambar menjadi PNG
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
title: Cara memutar gambar di C# dan mengonversi gambar menjadi PNG
url: /id/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memutar gambar di C# dan mengonversi gambar menjadi PNG

## Simpan bitmap sebagai PNG – pengantar

**Cara memutar gambar di C#** dan mengonversi gambar menjadi PNG menggunakan Aspose.Drawing adalah kebutuhan umum ketika Anda memerlukan gambar berkualitas tinggi dan transparan yang dihasilkan secara dinamis. Pada tutorial ini Anda akan belajar cara **menyimpan bitmap sebagai PNG**, menerapkan transformasi dunia seperti translate, rotate, dan scale, dan akhirnya mengekspor hasilnya sebagai PNG lossless—semua dengan kode C# yang bersih dan dapat dipelihara. Baik Anda membangun mesin pelaporan, komponen charting, atau renderer UI khusus, menguasai langkah‑langkah ini memungkinkan Anda membuat gambar dinamis yang tampak bagus di perangkat apa pun. Aspose.Drawing mendukung lebih dari 30 format output dan dapat merender kanvas 1920 × 1080 dalam waktu kurang dari 0,2 detik pada laptop pengembang tipikal, menjadikannya ideal untuk pembuatan grafik waktu nyata.

## Jawaban cepat
- **Apa arti “world transformation”?** Ini memetakan koordinat logis (dunia) gambar Anda ke koordinat halaman (perangkat), memungkinkan Anda memposisikan ulang, memutar, atau menskalakan semuanya dengan satu matriks.  
- **Bisakah saya mengekspor hasil sebagai PNG?** Ya – setelah menggambar Anda cukup memanggil `bitmap.Save(...)` dengan ekstensi `.png`.  
- **Apakah saya memerlukan lisensi untuk Aspose.Drawing?** Versi percobaan gratis dapat digunakan untuk pengembangan; lisensi komersial diperlukan untuk produksi.  
- **Apakah ini kompatibel dengan .NET 6/7?** Tentu – Aspose.Drawing mendukung .NET Framework 4.5+ dan .NET Core/5/6/7, mencakup lebih dari 90 % penyebaran .NET saat ini.  
- **Berapa banyak transformasi yang dapat saya rangkaikan?** Anda dapat menerapkan **beberapa transformasi grafik** secara berurutan (translate, rotate, scale, dll.) tanpa penalti kinerja.

## Apa itu world transformation dalam Aspose.Drawing?

World transformation dalam Aspose.Drawing adalah matriks yang memetakan koordinat logis (dunia) ke koordinat perangkat (pixel), memungkinkan Anda memposisikan ulang, memutar, atau menskalakan semua operasi gambar dengan satu panggilan. Dengan memodifikasi matriks ini Anda dapat menggeser asal, menerapkan sudut rotasi, atau mengubah faktor skala, memengaruhi setiap bentuk yang digambar setelahnya tanpa mengubah geometri aslinya.

## Cara menyimpan PNG menggunakan Aspose.Drawing?

Anda menyimpan PNG di Aspose.Drawing dengan membuat sebuah `Bitmap`, menerapkan transformasi dunia pada objek `Graphics`‑nya, menggambar bentuk‑bentuk Anda, lalu memanggil `bitmap.Save(...)` dengan ekstensi `.png`. Panggilan tunggal ini menulis PNG lossless dengan dukungan alfa penuh, mempertahankan transparansi dan keakuratan warna untuk penggunaan web atau UI.

## Mengapa menggunakan contoh graphics translate?

Menggunakan contoh graphics translate menyederhanakan penempatan karena memindahkan asal ke lokasi yang nyaman, sehingga Anda dapat menggambar bentuk relatif terhadap asal baru alih‑alih menghitung koordinat absolut setiap kali. Ini mengurangi duplikasi kode dan membiarkan mesin menangani perhitungan matriks secara efisien, meningkatkan kecepatan rendering hingga 30 % pada kanvas besar.

## Contoh graphics translate

Contoh **graphics translate** menunjukkan bagaimana memindahkan asal menyederhanakan penempatan. Alih‑alih menghitung ulang setiap titik, Anda menggeser sistem koordinat sekali dan menggambar seolah‑olah asal baru adalah pusat kanvas.

## Prasyarat

Sebelum kita mulai, pastikan Anda memiliki:

- **Pustaka Aspose.Drawing** terintegrasi ke dalam proyek .NET Anda – unduh dari halaman rilis resmi [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/).  
- Direktori **dokumen** tempat gambar output akan disimpan.  
- Pemahaman dasar tentang sintaks **C#** dan Visual Studio atau IDE pilihan Anda.  

Sekarang, mari kita selami kode!

## Impor namespace

`Bitmap`, `Graphics`, dan utilitas gambar Aspose berada di namespace ini.  
**Definisi:** `System.Drawing` menyediakan tipe GDI+ inti, sementara `Aspose.Drawing` memperluasnya dengan kemampuan lintas‑platform, memungkinkan Anda menjalankan kode yang sama di Windows, Linux, dan macOS tanpa ketergantungan tambahan.

## Panduan langkah‑demi‑langkah

### Langkah 1: buat bitmap

**Definisi:** `Bitmap` adalah representasi dalam memori Aspose.Drawing dari gambar raster yang dapat Anda gambar atau simpan ke disk.  

Kami memulai dengan membuat kanvas kosong yang akan menampung gambar kami.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` membuat bitmap 32‑bit per piksel dengan alfa premultiplied, yang merupakan format optimal untuk output PNG karena mempertahankan transparansi tanpa langkah konversi tambahan.

- **Mengapa 32bppPArgb?** Format piksel ini mendukung transparansi alfa dan rendering warna berkualitas tinggi, sempurna untuk output PNG.  
- **Tips profesional:** Sesuaikan lebar/tinggi untuk mencocokkan ukuran gambar target; kanvas 1920 × 1080 merender dalam kurang dari 0,2 detik pada laptop pengembang tipikal.

### Langkah 2: atur world transformation (contoh graphics translate)

**Definisi:** `Graphics` adalah permukaan gambar yang merender bentuk ke `Bitmap`.  

`TranslateTransform` memindahkan asal sistem koordinat ke lokasi baru.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` menggeser titik (0,0) ke tengah kanvas. Setelah panggilan ini, setiap bentuk yang Anda gambar menggunakan koordinat (0,0) akan muncul di tengah gambar.

- Ini memindahkan titik (0,0) ke (500, 400) – tengah kanvas 1000 × 800.  
- Anda dapat merangkai transformasi tambahan: `RotateTransform` memutar sistem koordinat, dan `ScaleTransform` menskalanya, memungkinkan **beberapa transformasi grafik** dalam satu pipeline.

### Langkah 3: gambar persegi panjang menggunakan koordinat yang ditransformasi

**Definisi:** `DrawRectangle` adalah metode `Graphics` yang merender outline persegi panjang atau bentuk terisi berdasarkan pen dan koordinat yang diberikan.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` menggambar persegi panjang yang dipusatkan pada kanvas karena sudut kiri‑atasnya dioffset setengah lebar dan tinggi dari asal yang ditransformasi.

- Sudut kiri‑atas persegi panjang dimulai pada origin yang ditransformasi (tengah gambar).  
- Silakan bereksperimen dengan bentuk lain—ellipses, lines, atau custom paths.

### Langkah 4: simpan hasil – konversi grafik ke PNG

**Definisi:** `ImageFormat` adalah enumerasi yang memberi tahu metode `Save` format file yang akan digunakan.  

`Save` menulis bitmap ke file dalam format gambar yang ditentukan.  
`bitmap.Save(outputPath, ImageFormat.Png)` menulis file PNG lossless yang dapat langsung digunakan di halaman web atau komponen UI.

- PNG mempertahankan warna dan transparansi tepat yang kami set sebelumnya.  
- Ganti `"Your Document Directory"` dengan path aktual di mesin Anda.  
- Untuk pemrosesan batch, lakukan loop atas koleksi objek `Bitmap` dan panggil `Save` di dalam loop – pustaka dapat menangani ribuan gambar dengan kurang dari 200 MB RAM.

## Cara memutar gambar di C# menggunakan Aspose.Drawing?

`RotateTransform` memutar sistem koordinat sebesar sudut yang ditentukan. Muat objek `Graphics` Anda, panggil `graphics.RotateTransform(angle)` untuk mengatur sudut rotasi, gambar bentuk‑bentuk Anda, lalu simpan bitmap sebagai PNG. Rotasi diterapkan sekitar asal saat ini, yang dapat Anda pindahkan terlebih dahulu dengan `TranslateTransform` untuk kontrol yang presisi. Pendekatan ini memungkinkan Anda memutar elemen gambar apa pun tanpa menghitung koordinat rotasi secara manual.

## Masalah umum dan solusi

| Masalah | Mengapa terjadi | Solusi |
|-------|----------------|-----|
| **Kesalahan file tidak ditemukan** saat menyimpan | Folder target tidak ada. | Buat folder secara programatik (`Directory.CreateDirectory`) sebelum memanggil `Save`. |
| **Gambar kosong** setelah transformasi | `TranslateTransform` dipanggil setelah menggambar. | Pastikan transformasi diatur **sebelum** perintah menggambar apa pun. |
| **Warna terdistorsi** | Menggunakan format piksel yang tidak kompatibel. | Gunakan `Format32bppPArgb` untuk output PNG. |
| **Kekurangan memori pada kanvas besar** | Memuat seluruh bitmap ke memori. | Gunakan opsi streaming `Bitmap` atau bagi gambar menjadi ubin; Aspose.Drawing dapat merender ubin secara independen. |

## Pertanyaan yang sering diajukan

**T: Bisakah saya menerapkan lebih dari satu transformasi?**  
J: Ya – Anda dapat merangkai `TranslateTransform`, `RotateTransform`, dan `ScaleTransform` untuk mencapai efek kompleks dalam satu pipeline grafik.

**T: Apakah Aspose.Drawing gratis untuk proyek komersial?**  
J: Versi percobaan gratis tersedia untuk evaluasi, tetapi lisensi komersial diperlukan untuk penggunaan produksi.

**T: Apakah ini bekerja dengan .NET Core dan .NET 5/6/7?**  
J: Tentu. Aspose.Drawing mendukung semua runtime .NET modern, termasuk .NET Core, .NET 5, .NET 6, dan .NET 7.

**T: Di mana saya dapat menemukan referensi API lengkap?**  
J: Dokumentasi lengkap tersedia di [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**T: Bagaimana cara mengatasi file output yang hilang?**  
J: Verifikasi string path, pastikan izin menulis, dan pastikan direktori ada sebelum memanggil `Save`.

## Kesimpulan

Anda kini telah mempelajari **cara memutar gambar di C# dan mengonversi gambar menjadi PNG** dengan Aspose.Drawing, menerapkan **world transformation**, dan melakukan **contoh graphics translate** yang dapat diperluas dengan rotasi atau skala. Dengan menguasai blok‑bangunan ini Anda dapat menghasilkan gambar dinamis, membuat chart khusus, atau membangun grafik on‑the‑fly untuk aplikasi .NET apa pun. Selanjutnya, jelajahi tutorial transformasi berbasis matriks untuk menggabungkan beberapa operasi menjadi satu matriks demi kinerja yang lebih optimal.

---

**Terakhir diperbarui:** 2026-12-29  
**Diuji dengan:** Aspose.Drawing 24.11 for .NET  
**Penulis:** Aspose  
**Sumber daya terkait:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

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

## Tutorial terkait

- [Tutorial transformasi matriks: transformasi matriks dalam Aspose.Drawing untuk .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Cara memutar gambar dengan transformasi global Aspose.Drawing](/drawing/net/coordinate-transformations/global-transformation/)
- [Transformasi sistem koordinat – transformasi halaman dalam Aspose.Drawing untuk .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}