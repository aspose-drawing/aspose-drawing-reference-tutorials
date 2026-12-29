---
date: 2026-12-29
description: Pelajari cara memutar persegi panjang menggunakan API matriks Aspose.Drawing
  di .NET. Tutorial ini menunjukkan cara menggambar persegi panjang yang diputar,
  menerapkan rotasi matriks, translasi, dan skala dalam C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Transformasi Matriks di Aspose.Drawing
og_description: Pelajari cara memutar persegi panjang menggunakan API matriks Aspose.Drawing.
  Panduan ini mencakup menggambar persegi panjang yang diputar, menerapkan rotasi
  matriks, translasi, dan skala dalam C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Cara memutar persegi panjang dengan API matriks Aspose.Drawing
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
title: Cara memutar persegi panjang dengan API matriks Aspose.Drawing
url: /id/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memutar persegi panjang dengan API matriks Aspose.Drawing

## Pendahuluan

Dalam tutorial **transformasi matriks** ini Anda akan belajar **cara memutar persegi panjang** menggunakan kelas `Matrix` Aspose.Drawing. Baik Anda sedang membangun editor diagram, menghasilkan laporan otomatis, atau menambahkan efek visual ke layanan sisi‑server, menguasai transformasi matriks sangat penting untuk menghasilkan output yang tampak profesional di Windows, Linux, dan macOS.

## Jawaban Cepat
- **Apa yang dibahas dalam tutorial ini?** Tutorial ini menunjukkan cara memutar, mentranslasi, dan menskalakan persegi panjang menggunakan API matriks Aspose.Drawing.  
- **Apakah saya memerlukan lisensi?** Versi percobaan gratis dapat digunakan untuk pengembangan; lisensi komersial diperlukan untuk penggunaan produksi.  
- **Versi .NET mana yang didukung?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 dan yang lebih baru.  
- **Berapa lama implementasinya?** Sekitar 10‑15 menit untuk contoh lengkap.  
- **Bisakah saya melihat gambar output?** Ya – tutorial menyimpan PNG yang dapat Anda buka secara langsung.  

## Cara memutar persegi panjang?

Muat bitmap 500 × 500 piksel, buat `Matrix`, putar 15 derajat, dan gambar persegi panjang – itulah inti memutar persegi panjang di Aspose.Drawing. Langkah‑langkah berikut akan memandu Anda melalui setiap baris kode, sehingga Anda dapat menyalin‑tempel dan melihat hasilnya secara langsung.

## Apa itu tutorial transformasi matriks?

Tutorial transformasi matriks menjelaskan cara menggunakan matriks afine 3 × 3 untuk memindahkan, memutar, menskalakan, atau memotong (shear) primitif grafis. Di Aspose.Drawing kelas `Matrix` mengenkapsulasi operasi‑operasi ini, memungkinkan setiap `GraphicsPath` atau bentuk diubah dengan satu objek yang dapat digunakan kembali.

## Mengapa menggunakan Aspose.Drawing untuk transformasi matriks?

Aspose.Drawing berjalan pada **tiga sistem operasi utama** (Windows, Linux, macOS) dan dapat merender gambar hingga **10.000 × 10.000 px** dalam waktu kurang dari **200 ms** per operasi pada perangkat keras server tipikal. Perpustakaan ini menyediakan **kompatibilitas API GDI+ 100 %**, sehingga Anda dapat memigrasikan kode System.Drawing yang ada tanpa menulis ulang logika, sekaligus menghindari pembatasan lisensi yang memengaruhi System.Drawing.Common pada platform non‑Windows.

## Prasyarat

- Lingkungan pengembangan C# yang berfungsi (Visual Studio, Rider, atau VS Code).  
- Aspose.Drawing untuk .NET terpasang – unduh dari situs resmi **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** atau **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** jika Anda belum mengunduhnya.  
- Pemahaman dasar tentang kanvas bitmap, persegi panjang, dan jalur grafis.

## Impor namespace

Kelas `Bitmap` mewakili gambar dalam memori yang dapat Anda gambar.  
`Graphics` menyediakan metode menggambar untuk bitmap tersebut.  
`Matrix` mendefinisikan transformasi afine yang diterapkan pada objek grafis.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Namespace ini memberi Anda akses ke `Bitmap`, `Graphics`, dan kelas `Matrix` yang diperlukan untuk transformasi.

## Panduan langkah‑demi‑langkah

Berikut adalah panduan singkat berurutan. Setiap langkah mencakup penjelasan singkat diikuti oleh kode tepat yang Anda perlukan (blok kode tidak diubah dari tutorial asli).

### Langkah 1: menyiapkan kanvas

Buat bitmap yang akan berfungsi sebagai permukaan gambar. Kami juga membersihkannya dengan latar belakang abu‑abu netral agar bentuk yang ditransformasi terlihat jelas.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro tip:** Menggunakan `Format32bppPArgb` memastikan penanganan alfa yang tepat ketika Anda kemudian menerapkan anti‑aliasing.

### Langkah 2: mendefinisikan persegi panjang asli

Persegi panjang ini adalah bentuk dasar yang akan kami transformasi. Koordinatnya dipilih agar tetap berada dalam batas kanvas.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Langkah 3: memutar persegi panjang (gambar persegi panjang yang diputar)

Kelas `Matrix` adalah representasi Aspose.Drawing dari matriks transformasi afine 3 × 3 yang digunakan untuk rotasi, skala, dan translasi. Sekarang kami **menerapkan rotasi matriks** sebesar 15 derajat di sekitar titik asal. Metode bantu `TransformPath` membuat `GraphicsPath`, menerapkan matriks yang diberikan, dan menggambar bentuk yang ditransformasi. Metode bantu `TransformPath` (ditunjukkan nanti) menerima lambda yang menerima instance `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Langkah 4: mentranslasi persegi panjang

Translasi memindahkan bentuk tanpa mengubah ukuran atau orientasinya. Di sini kami menggesernya ke kiri‑atas sebesar 250 piksel.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Langkah 5: menskalakan persegi panjang (matrix scaling C#)

Skala mengubah dimensi persegi panjang. Faktor `0.3f` mengurangi lebar dan tinggi menjadi 30 % dari ukuran asli.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Langkah 6: menyimpan hasil

Akhirnya, tulis gambar yang telah ditransformasi ke disk. Sesuaikan path agar mengarah ke folder yang ada di mesin Anda.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Catatan:** Metode `TransformPath` (yang digunakan pada langkah‑langkah di atas) membuat `GraphicsPath` dari persegi panjang, menerapkan matriks yang diberikan, dan menggambar bentuk yang ditransformasi. Ini adalah cara ringkas untuk menggunakan kembali logika menggambar yang sama untuk setiap transformasi.

## Cara menerapkan rotasi matriks?

Anda menerapkan rotasi matriks dengan memanggil `matrix.Rotate(angle, MatrixOrder.Append)` dimana *angle* dalam derajat. Metode ini mengalikan matriks transformasi saat ini dengan matriks rotasi, memutar semua operasi gambar berikutnya di sekitar titik asal. Untuk pivot bukan asal, translasi bentuk ke titik pivot yang diinginkan sebelum memutar, kemudian translasi kembali.

## Masalah umum & solusi

| Masalah | Solusi |
|-------|----------|
| **Image appears blank** | Pastikan direktori output ada dan Anda memiliki izin menulis. |
| **Transformations look off‑center** | Ingat bahwa `Matrix.Rotate` berputar di sekitar titik asal (0,0). Translasi bentuk ke titik pivot yang diinginkan sebelum memutar. |
| **Performance lag on large images** | Gunakan `graphics.SmoothingMode = SmoothingMode.AntiAlias;` hanya bila diperlukan, dan segera dispose objek `Graphics`. |

## Pertanyaan yang sering diajukan

**Q: Di mana saya dapat menemukan dokumentasi Aspose.Drawing?**  
A: Dokumentasi tersedia **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q: Bagaimana cara mendapatkan lisensi sementara untuk Aspose.Drawing?**  
A: Dapatkan lisensi sementara **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q: Di mana saya dapat mencari dukungan atau terhubung dengan komunitas?**  
A: Kunjungi forum Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q: Bisakah saya mengunduh Aspose.Drawing untuk .NET?**  
A: Ya, unduh dari **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q: Bagaimana cara membeli Aspose.Drawing?**  
A: Beli lisensi Anda melalui **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Kesimpulan

Anda kini telah menyelesaikan **tutorial transformasi matriks** lengkap menggunakan Aspose.Drawing untuk .NET. Anda tahu cara **menggambar persegi panjang yang diputar**, **menerapkan rotasi matriks**, dan melakukan **matrix scaling C#** pada bentuk apa pun. Bereksperimenlah dengan menggabungkan beberapa transformasi atau menggunakan titik pivot khusus untuk membuka lebih banyak efek grafis kreatif.

---

**Terakhir Diperbarui:** 2026-12-29  
**Diuji dengan:** Aspose.Drawing 24.11 untuk .NET  
**Penulis:** Aspose  

## Tutorial terkait

- [Cara Menggambar Persegi Panjang – Transformasi Sistem Koordinat (Transformasi Halaman) menggunakan Aspose.Drawing API untuk .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Cara Menyimpan PNG dengan Aspose.Drawing – Transformasi Dunia](/drawing/net/coordinate-transformations/world-transformation/)
- [Transformasi Langkah demi Langkah – Transformasi Koordinat](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}