---
date: 2026-12-29
description: Aspose.Drawing の matrix API を .NET で使用して矩形を回転させる方法を学びます。このチュートリアルでは、回転した矩形の描画、matrix
  の回転、平行移動、スケーリングを C# で適用する方法を示します。
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Aspose.Drawing の Matrix Transformations
og_description: Aspose.Drawing の matrix API を .NET で使用して矩形を回転させる方法を学びます。このチュートリアルでは、回転した矩形の描画、matrix
  の回転、平行移動、スケーリングを C# で適用する方法を示します。
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Aspose.Drawing の matrix API を使用した矩形の回転方法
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
title: Aspose.Drawing の matrix API を使用した矩形の回転方法
url: /ja/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Drawing の matrix API を使用した矩形の回転方法

## はじめに

この **matrix transformation tutorial** では、Aspose.Drawing の `Matrix` クラスを使用して **矩形の回転方法** を学びます。ダイアグラムエディタの構築、レポートの自動生成、サーバーサイドサービスへのビジュアルエフェクト追加など、matrix transformation をマスターすることは、Windows、Linux、macOS でプロフェッショナルな出力を実現するために不可欠です。

## クイック回答
- **このチュートリアルの内容は何ですか？** Aspose.Drawing の matrix API を使用して、矩形の回転、平行移動、スケーリングの方法を示します。  
- **ライセンスは必要ですか？** 開発には無料トライアルで動作しますが、本番環境では商用ライセンスが必要です。  
- **対応している .NET バージョンは？** .NET Framework 4.5+、.NET Core 3.1+、.NET 5/6/7 以降をサポートしています。  
- **実装にどれくらい時間がかかりますか？** 完全な例でおおよそ 10‑15 分です。  
- **出力画像を見ることはできますか？** はい – チュートリアルは PNG を保存し、すぐに開くことができます。

## 矩形を回転させる方法は？

500 × 500 ピクセルのビットマップをロードし、`Matrix` を作成して 15 度回転させ、矩形を描画します – これが Aspose.Drawing で矩形を回転させる核心です。以下の手順でコードの各行を解説するので、コピー＆ペーストしてすぐに結果を確認できます。

## matrix transformation tutorial とは何ですか？

matrix transformation tutorial は、3 × 3 のアフィン行列を使用してグラフィックプリミティブを移動、回転、スケール、またはせん断する方法を解説します。Aspose.Drawing では `Matrix` クラスがこれらの操作をカプセル化し、任意の `GraphicsPath` やシェイプを単一の再利用可能オブジェクトで変換できるようにします。

## なぜ matrix transformation に Aspose.Drawing を使用するのか？

Aspose.Drawing は **3 つの主要なオペレーティングシステム**（Windows、Linux、macOS）で動作し、典型的なサーバーハードウェア上で 1 回の操作あたり **200 ms** 未満で **10,000 × 10,000 px** までの画像をレンダリングできます。このライブラリは **100 % GDI+ API 互換性** を提供するため、既存の System.Drawing コードをロジックを書き換えることなく移行でき、非 Windows プラットフォームでの System.Drawing.Common のライセンス制限も回避できます。

## 前提条件

- C# の開発環境（Visual Studio、Rider、または VS Code）が動作すること。  
- Aspose.Drawing for .NET がインストールされていること – まだダウンロードしていない場合は公式サイトから **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** または **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** をダウンロードしてください。  
- ビットマップキャンバス、矩形、グラフィックパスの基本的な理解。

## 名前空間のインポート

`Bitmap` クラスは、描画対象となるメモリ上の画像を表します。  
`Graphics` はそのビットマップに対する描画メソッドを提供します。  
`Matrix` はグラフィックオブジェクトに適用されるアフィン変換を定義します。

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

これらの名前空間により、変換に必要な `Bitmap`、`Graphics`、`Matrix` クラスにアクセスできます。

## ステップバイステップガイド

以下は簡潔な番号付きの手順です。各ステップは簡単な説明と、必要な正確なコード（コードブロックは元のチュートリアルと同じです）を含みます。

### Step 1: キャンバスの設定

描画面となるビットマップを作成します。また、変換された形状が際立つように中立的なグレー背景でクリアします。

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **プロのコツ:** `Format32bppPArgb` を使用すると、後でアンチエイリアスを適用する際に正しいアルファ処理が保証されます。

### Step 2: 元の矩形を定義

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Step 3: 矩形を回転させる（回転した矩形を描画）

`Matrix` クラスは、Aspose.Drawing が提供する 3 × 3 アフィン変換行列の表現です。ここでは原点を中心に 15 度の **apply matrix rotation** を行います。ヘルパーメソッド `TransformPath` は `GraphicsPath` を作成し、与えられた行列を適用して変換された形状を描画します。ヘルパーメソッド `TransformPath`（後述）は、`Matrix` インスタンスを受け取るラムダ式を引数に取ります。

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Step 4: 矩形を平行移動

平行移動は形状のサイズや向きを変えずに位置を移動させます。ここでは左上方向に 250 ピクセルシフトします。

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Step 5: 矩形をスケール（matrix scaling C#）

スケーリングは矩形の寸法を変更します。`0.3f` の係数は幅と高さの両方を元のサイズの 30 % に縮小します。

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Step 6: 結果を保存

最後に、変換された画像をディスクに書き込みます。パスはご使用のマシンに存在するフォルダーを指すように調整してください。

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **注意:** 上記のステップで使用される `TransformPath` メソッドは、矩形から `GraphicsPath` を作成し、提供された行列を適用して変換された形状を描画します。各変換で同じ描画ロジックを再利用するコンパクトな方法です。

## matrix rotation を適用する方法は？

`matrix.Rotate(angle, MatrixOrder.Append)` を呼び出すことで matrix rotation を適用します。*angle* は度数で指定します。このメソッドは現在の変換行列に回転行列を掛け合わせ、以降のすべての描画操作を原点周りに回転させます。原点以外のピボットで回転させる場合は、回転前に形状を目的のピボット点へ平行移動し、回転後に元に戻します。

## 一般的な問題と解決策

| 問題 | 解決策 |
|-------|----------|
| **Image appears blank** | 出力ディレクトリが存在し、書き込み権限があることを確認してください。 |
| **Transformations look off‑center** | `Matrix.Rotate` は原点 (0,0) 周りに回転することを覚えておいてください。回転前に形状を目的のピボット点へ平行移動します。 |
| **Performance lag on large images** | 必要なときだけ `graphics.SmoothingMode = SmoothingMode.AntiAlias;` を使用し、`Graphics` オブジェクトは速やかに破棄してください。 |

## よくある質問

**Q: Aspose.Drawing のドキュメントはどこで見つけられますか？**  
A: ドキュメントは **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)** で入手可能です。

**Q: Aspose.Drawing の一時ライセンスはどう取得しますか？**  
A: **[temporary license page](https://purchase.aspose.com/temporary-license/)** から取得してください。

**Q: サポートやコミュニティへの参加はどこでできますか？**  
A: Aspose.Drawing フォーラム **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)** をご覧ください。

**Q: Aspose.Drawing for .NET をダウンロードできますか？**  
A: はい、**[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)** からダウンロードしてください。

**Q: Aspose.Drawing を購入するには？**  
A: ライセンスは **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)** から購入してください。

## 結論

これで Aspose.Drawing for .NET を使用した完全な **matrix transformation tutorial** が完了しました。**draw rotated rectangle**、**apply matrix rotation**、**matrix scaling C#** の方法を習得しました。複数の変換を連結したり、カスタムピボット点を使用したりして、さらにクリエイティブなグラフィック効果を試してみてください。

---

**最終更新日:** 2026-12-29  
**テスト環境:** Aspose.Drawing 24.11 for .NET  
**作者:** Aspose  

## 関連チュートリアル

- [矩形の描画方法 – 座標系変換（ページ変換） Aspose.Drawing API for .NET を使用](/drawing/net/coordinate-transformations/page-transformation/)
- [Aspose.Drawing で PNG を保存する方法 – ワールド変換](/drawing/net/coordinate-transformations/world-transformation/)
- [ステップバイステップ変換 – 座標変換](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}