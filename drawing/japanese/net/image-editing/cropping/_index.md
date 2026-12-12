---
date: 2026-12-12
description: .NET 開発者向けに、System.Drawing のクロスプラットフォーム代替である Aspose.Drawing API を使用して、画像を
  PNG にバッチでトリミングする方法を学びます。
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: 画像トリミングチュートリアル – Aspose.Drawing
og_description: System.Drawing のクロスプラットフォーム代替である Aspose.Drawing を使用して、画像を PNG に素早くバッチトリミングする方法を学びます。.NET
  開発者向けに、複数ファイルを効率的に処理する手順をステップバイステップでご案内します。
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: .NET 用 Aspose.Drawing で画像を PNG にバッチトリミングする方法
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
title: .NET 用 Aspose.Drawing を使用して画像を PNG にバッチでトリミングする方法
url: /ja/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing for .NET を使用した画像のバッチクロップ（PNG）方法

このガイドでは、System.Drawing のモダンなクロスプラットフォーム代替である Aspose.Drawing を使用して、画像を PNG に **バッチクロップ** する方法を学びます。.NET 環境で **画像を PNG にクロップ** する必要がある場合、迅速かつ信頼性が高く、スケールして処理できます。画像の読み込み、クロップ領域の定義、PNG ファイルとして保存する手順をすべて Aspose.Drawing で実演します。また、単一画像のフローを拡張して、**複数の画像を数秒で処理** できる **バッチクロップ** パイプラインの作り方も紹介します。

## クイック回答
- **どのライブラリを使用すべきですか？** Aspose.Drawing for .NET (System.Drawing.Common のフル機能代替)  
- **基本的なクロップにかかる時間は？** 現代の CPU では単一画像で通常 1 秒未満です  
- **PNG にクロップできますか？** はい – クロップしたビットマップを PNG ファイルとして保存します（ステップ 6 を参照）  
- **ライセンスは必要ですか？** 開発には無料トライアルで動作しますが、製品環境では商用ライセンスが必要です  
- **バッチ処理は可能ですか？** もちろんです – 同じ手順をループで包むことで、複数ファイルを数秒で処理できます  

## PNG への画像バッチクロップ方法

`new Bitmap(path)` で各ソースファイルを読み込み、クロップ領域用の空の `Bitmap` を作成し、`Graphics.DrawImage` で選択した矩形を描画し、最後に `Save("output.png", ImageFormat.Png)` を呼び出します。これら 6 行をディレクトリを走査する `foreach` ループで囲むだけで、数十枚の画像を数秒で処理できる完全なバッチクロップソリューションが完成します。

## バッチクロップに Aspose.Drawing を使用する理由

Aspose.Drawing は **Windows、Linux、macOS** 上で動作し、一般的なサーバークラス CPU で **500 ピクセル以上の画像を 0.5 秒未満** で処理し、**50 以上の画像フォーマット** をフルアルファチャンネル保持でサポートします。ネイティブ GDI+ 依存性がないため、同じコードをコンテナ、Azure App Service、AWS Lambda などに追加ライブラリなしでデプロイでき、大規模な画像パイプラインに最適です。詳細なサポートは [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) をご覧ください。

## “crop image to PNG” とは何ですか？

`crop image to PNG` 操作は、ソースビットマップから矩形領域を抽出し、その領域を PNG ファイルに書き出します。PNG はアルファチャンネルを保持し、ロスレス圧縮を提供するため、サムネイル、アイコン、UI アセット、または品質と透過性が必要なあらゆるシーンに最適です。

## Aspose.Drawing が System.Drawing の代替となる理由

Aspose.Drawing は、完全なクロスプラットフォーム互換性を提供し、ネイティブ GDI+ ライブラリを不要にすることで、System.Drawing のドロップイン置換として機能します。幅広いピクセルフォーマットをサポートし、高性能な画像操作を実現し、アルファチャンネル処理や豊富なフォーマットサポートといった高度な機能も備えているため、シンプルな編集から大規模なバッチ処理まで幅広く利用できます。

## 前提条件

本題に入る前に、以下が揃っていることを確認してください。

- **Aspose.Drawing ライブラリ** を .NET プロジェクトに組み込んでください。ダウンロードは [Aspose.Drawing download page](https://releases.aspose.com/drawing/net/) から取得できます。  
- クロップしたいソース画像が入っているフォルダー。コードスニペット中の `"Your Document Directory"` を実際のパスに置き換えてください。

## 名前空間のインポート

`System.Drawing` 名前空間は、Aspose.Drawing が拡張する `Bitmap`、`Graphics` などの型へのアクセスを提供します。

```csharp
using System.Drawing;
```

## ステップバイステップガイド

### ステップ 1: ビットマップキャンバスの作成

`Bitmap` はメモリ内に保存された画像を表し、ピクセル単位の操作が可能です。  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

まず、クロップ結果を保持できるサイズの空白キャンバスから始めます。幅と高さは抽出する領域のサイズに合わせて調整してください。

### ステップ 2: Graphics オブジェクトの作成

`Graphics` はビットマップ上に形状、テキスト、または他の画像を描画するための描画サーフェスを提供します。  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

`Graphics` オブジェクトを使用してキャンバスに描画できます。`InterpolationMode` はスケーリングや変形時のピクセル値計算方法を制御し、`NearestNeighbor` はシャープなエッジに適しています。

### ステップ 3: クロップする画像の読み込み

`Image`（または `Bitmap`）はソースファイルをメモリに読み込み、操作の準備をします。  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

ソース画像を読み込みます。パスが既存のファイルを指していることを確認してください。存在しない場合は例外がスローされます。

### ステップ 4: ソースおよびデスティネーション矩形の定義

`Rectangle` は X、Y、幅、高さの値で矩形領域を定義します。  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` は元画像のどの部分を保持するか API に指示します。ここでは左上の 50 × 40 ピクセル領域を選択しています。同じ矩形を `destinationRect` に割り当てることで、クロップ領域を元のサイズのまま保持します。

### ステップ 5: クロップ操作の実行

`Graphics.DrawImage` は指定されたソース矩形とデスティネーション矩形を使用して、ある画像の一部を別の画像にコピーします。  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

これがコアとなる **crop image to PNG** 操作です。メソッドはソース矩形を尊重し、選択されたピクセルだけをデスティネーションビットマップに書き込みます。

### ステップ 6: クロップした画像の保存（crop image to PNG）

`Bitmap.Save` はメモリ上のビットマップを指定されたフォーマットでファイルに書き出します。  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

最後に、キャンバスを PNG ファイルとしてディスクに書き出します。PNG はアルファチャンネルを保持し、ロスレス品質を提供するため、UI アセットに最適です。

## ループで画像をバッチクロップする方法

`foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))` で各ファイルパスを反復し、ループ内でステップ 1‑6 を繰り返し、結果をターゲットフォルダーに保存します。このパターンは線形にスケールし、`Parallel.ForEach` を使用してさらに高速化でき、画像を効率的かつ迅速に処理します。

## よくある落とし穴とヒント

- **ピクセルフォーマットの不一致** – ソース画像とキャンバスのビットマップが互換性のあるピクセルフォーマットを共有していることを確認し、色ずれを防ぎます。  
- **GDI オブジェクトの破棄** – `Bitmap` と `Graphics` を `using` 文で囲むか、手動で `Dispose()` を呼び出してください。そうしないとアンマネージドリソースがリークする可能性があります。  
- **座標エラー** – 矩形の座標はゼロベースです。ソース画像の境界を超える矩形を選択すると例外が発生します。  

## よくある質問

**Q: Aspose.Drawing で任意のフォーマットの画像をクロップできますか？**  
A: はい、Aspose.Drawing は PNG、JPEG、BMP、GIF、TIFF など幅広いフォーマットをサポートしているため、事実上すべての画像タイプをクロップできます。

**Q: 高度なクロップオプションはありますか？**  
A: もちろんです。`GraphicsPath`、`Matrix` 変換を組み合わせたり、`ImageProcessor` クラスを使用して円形クロップなどの複雑な選択を行うことができます。

**Q: 単一画像に複数回のクロップ操作を適用できますか？**  
A: はい。最初のクロップ後、結果のビットマップを新しいソースとして再利用し、プロセスを繰り返すことで複数のクロップを連鎖させることができます。

**Q: Aspose.Drawing はバッチ画像処理に適していますか？**  
A: はい。その軽量な API とネイティブ依存性の欠如により、サーバー上で大量の画像コレクションを処理するのに最適です。

**Q: Aspose.Drawing に関する質問のサポートはどこで受けられますか？**  
A: [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) にアクセスして支援を求め、コミュニティとつながってください。

## 関連チュートリアル

- [Aspose.Drawing を使用した BMP のロード、PNG への変換およびその他フォーマット](/drawing/net/image-editing/load-save/)
- [.NET 用 Aspose.Drawing のライセンス取得方法 – aspose.drawing のライセンス方法](/drawing/net/licensing/)
- [矩形の描画方法 – Aspose.Drawing API for .NET を使用した座標系変換（ページ変換）](/drawing/net/coordinate-transformations/page-transformation/)

**最終更新日:** 2026-12-12  
**テスト環境:** Aspose.Drawing 24.11 for .NET  
**作者:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}