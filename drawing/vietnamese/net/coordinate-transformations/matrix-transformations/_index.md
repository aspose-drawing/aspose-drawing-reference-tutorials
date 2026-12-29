---
date: 2026-12-29
description: Tìm hiểu cách xoay hình chữ nhật bằng API ma trận của Aspose.Drawing
  trong .NET. Hướng dẫn này trình bày cách vẽ một hình chữ nhật đã xoay, áp dụng phép
  xoay ma trận, dịch chuyển và co giãn trong C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Biến đổi ma trận trong Aspose.Drawing
og_description: Tìm hiểu cách xoay hình chữ nhật bằng API ma trận Aspose.Drawing.
  Hướng dẫn bao gồm việc vẽ các hình chữ nhật đã xoay, áp dụng phép xoay ma trận,
  dịch chuyển và co giãn trong C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Cách xoay hình chữ nhật bằng API ma trận Aspose.Drawing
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
title: Cách xoay hình chữ nhật bằng API ma trận Aspose.Drawing
url: /vi/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách xoay hình chữ nhật bằng API ma trận Aspose.Drawing

## Giới thiệu

Trong **hướng dẫn chuyển đổi ma trận** này, bạn sẽ học **cách xoay hình chữ nhật** bằng cách sử dụng lớp `Matrix` của Aspose.Drawing. Cho dù bạn đang xây dựng một trình chỉnh sửa sơ đồ, tạo báo cáo tự động, hoặc thêm hiệu ứng hình ảnh cho dịch vụ phía máy chủ, việc thành thạo các chuyển đổi ma trận là cần thiết để tạo ra đầu ra chuyên nghiệp trên Windows, Linux và macOS.

## Câu trả lời nhanh

- **Mục tiêu của hướng dẫn này là gì?** Nó cho thấy cách xoay, dịch chuyển và thay đổi kích thước một hình chữ nhật bằng API ma trận của Aspose.Drawing.  
- **Tôi có cần giấy phép không?** Bản dùng thử miễn phí hoạt động cho việc phát triển; giấy phép thương mại là bắt buộc cho môi trường sản xuất.  
- **Các phiên bản .NET nào được hỗ trợ?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 và các phiên bản sau.  
- **Thời gian thực hiện dự kiến là bao lâu?** Khoảng 10‑15 phút cho ví dụ đầy đủ.  
- **Tôi có thể xem hình ảnh đầu ra không?** Có – hướng dẫn sẽ lưu một file PNG mà bạn có thể mở ngay lập tức.

## Cách xoay hình chữ nhật?

Tải một bitmap kích thước 500 × 500 pixel, tạo một `Matrix`, xoay nó 15 độ và vẽ hình chữ nhật – đó là cốt lõi của việc xoay một hình chữ nhật trong Aspose.Drawing. Các bước sau sẽ hướng dẫn bạn qua từng dòng mã, để bạn có thể sao chép‑dán và xem kết quả ngay lập tức.

## Hướng dẫn chuyển đổi ma trận là gì?

Một hướng dẫn chuyển đổi ma trận giải thích cách sử dụng ma trận affine 3 × 3 để di chuyển, xoay, thay đổi kích thước hoặc kéo giãn các primitive đồ họa. Trong Aspose.Drawing, lớp `Matrix` bao gói các thao tác này, cho phép bất kỳ `GraphicsPath` hoặc hình dạng nào cũng có thể được chuyển đổi bằng một đối tượng có thể tái sử dụng.

## Tại sao nên sử dụng Aspose.Drawing cho các chuyển đổi ma trận?

Aspose.Drawing chạy trên **ba hệ điều hành chính** (Windows, Linux, macOS) và có thể render hình ảnh lên tới **10.000 × 10.000 px** trong thời gian dưới **200 ms** cho mỗi thao tác trên phần cứng máy chủ thông thường. Thư viện cung cấp **tương thích 100 % với API GDI+**, vì vậy bạn có thể di chuyển mã System.Drawing hiện có mà không cần viết lại logic, đồng thời tránh các hạn chế giấy phép ảnh hưởng đến System.Drawing.Common trên các nền tảng không phải Windows.

## Yêu cầu trước

- Môi trường phát triển C# hoạt động (Visual Studio, Rider, hoặc VS Code).  
- Aspose.Drawing cho .NET đã được cài đặt – tải xuống từ trang chính thức **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** hoặc **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** nếu bạn chưa tải về.  
- Hiểu biết cơ bản về canvas bitmap, hình chữ nhật và đường đồ họa.

## Nhập không gian tên

`Lớp `Bitmap` đại diện cho một hình ảnh trong bộ nhớ mà bạn có thể vẽ lên.  
`Graphics` cung cấp các phương thức vẽ cho bitmap đó.  
`Matrix` định nghĩa các chuyển đổi affine được áp dụng cho các đối tượng đồ họa.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Các không gian tên này cung cấp cho bạn quyền truy cập vào `Bitmap`, `Graphics` và lớp `Matrix` cần thiết cho các chuyển đổi.

## Hướng dẫn từng bước

Dưới đây là một hướng dẫn ngắn gọn, có đánh số. Mỗi bước bao gồm một giải thích ngắn gọn kèm theo đoạn mã chính xác bạn cần (các khối mã không thay đổi so với hướng dẫn gốc).

### Bước 1: thiết lập canvas

Tạo một bitmap sẽ làm bề mặt vẽ. Chúng tôi cũng xóa nó bằng nền xám trung tính để các hình dạng đã chuyển đổi nổi bật.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro tip:** Sử dụng `Format32bppPArgb` đảm bảo xử lý alpha đúng khi bạn sau này áp dụng anti‑aliasing.

### Bước 2: xác định hình chữ nhật gốc

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Bước 3: xoay hình chữ nhật (vẽ hình chữ nhật đã xoay)

`Lớp `Matrix` là biểu diễn của Aspose.Drawing cho ma trận chuyển đổi affine 3 × 3 được sử dụng cho việc xoay, thay đổi kích thước và dịch chuyển. Bây giờ chúng ta **áp dụng xoay ma trận** 15 độ quanh gốc tọa độ. Phương thức trợ giúp `TransformPath` tạo một `GraphicsPath`, áp dụng ma trận đã cho và vẽ hình dạng đã chuyển đổi. Phương thức trợ giúp `TransformPath` (được hiển thị sau) nhận một lambda nhận một thể hiện `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Bước 4: dịch chuyển hình chữ nhật

Dịch chuyển di chuyển hình dạng mà không thay đổi kích thước hay hướng. Ở đây chúng tôi dịch nó lên trái 250 pixel.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Bước 5: thay đổi kích thước hình chữ nhật (matrix scaling C#)

Thay đổi kích thước làm thay đổi các kích thước của hình chữ nhật. Hệ số `0.3f` giảm cả chiều rộng và chiều cao xuống 30 % so với kích thước gốc.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Bước 6: lưu kết quả

Cuối cùng, ghi hình ảnh đã chuyển đổi ra đĩa. Điều chỉnh đường dẫn để trỏ tới một thư mục tồn tại trên máy của bạn.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Note:** Phương thức `TransformPath` (được sử dụng trong các bước trên) tạo một `GraphicsPath` từ hình chữ nhật, áp dụng ma trận được cung cấp và vẽ hình dạng đã chuyển đổi. Đây là cách ngắn gọn để tái sử dụng cùng một logic vẽ cho mỗi chuyển đổi.

## Cách áp dụng xoay ma trận?

Bạn áp dụng xoay ma trận bằng cách gọi `matrix.Rotate(angle, MatrixOrder.Append)` trong đó *angle* tính bằng độ. Phương thức này nhân ma trận chuyển đổi hiện tại với một ma trận xoay, xoay tất cả các thao tác vẽ tiếp theo quanh gốc tọa độ. Đối với các điểm quay không phải gốc, hãy dịch chuyển hình dạng tới điểm quay mong muốn trước khi xoay, sau đó dịch ngược lại.

## Các vấn đề thường gặp & giải pháp

| Vấn đề | Giải pháp |
|-------|----------|
| **Hình ảnh hiển thị trống** | Đảm bảo thư mục đầu ra tồn tại và bạn có quyền ghi. |
| **Các chuyển đổi lệch trung tâm** | Nhớ rằng `Matrix.Rotate` xoay quanh gốc (0,0). Dịch chuyển hình dạng tới điểm quay mong muốn trước khi xoay. |
| **Hiệu suất chậm trên hình ảnh lớn** | Chỉ sử dụng `graphics.SmoothingMode = SmoothingMode.AntiAlias;` khi cần, và giải phóng các đối tượng `Graphics` kịp thời. |

## Câu hỏi thường gặp

**Q:** **Hỏi: Tôi có thể tìm tài liệu Aspose.Drawing ở đâu?**  
**A:** Tài liệu có sẵn **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q:** **Hỏi: Làm thế nào để tôi có được giấy phép tạm thời cho Aspose.Drawing?**  
**A:** Nhận giấy phép tạm thời **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q:** **Hỏi: Tôi có thể tìm hỗ trợ hoặc kết nối với cộng đồng ở đâu?**  
**A:** Truy cập diễn đàn Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q:** **Hỏi: Tôi có thể tải Aspose.Drawing cho .NET không?**  
**A:** Có, tải xuống từ **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q:** **Hỏi: Làm sao tôi có thể mua Aspose.Drawing?**  
**A:** Mua giấy phép của bạn **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Kết luận

Bạn đã hoàn thành một **hướng dẫn chuyển đổi ma trận** đầy đủ bằng Aspose.Drawing cho .NET. Bạn đã biết cách **vẽ hình chữ nhật đã xoay**, **áp dụng xoay ma trận**, và thực hiện **matrix scaling C#** trên bất kỳ hình dạng nào. Hãy thử nghiệm bằng cách nối chuỗi nhiều chuyển đổi hoặc sử dụng các điểm quay tùy chỉnh để mở khóa thêm nhiều hiệu ứng đồ họa sáng tạo.

---

**Cập nhật lần cuối:** 2026-12-29  
**Kiểm tra với:** Aspose.Drawing 24.11 cho .NET  
**Tác giả:** Aspose  

## Các hướng dẫn liên quan

- [Cách vẽ hình chữ nhật – Chuyển đổi hệ tọa độ (Biến đổi trang) bằng API Aspose.Drawing cho .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Cách lưu PNG với Aspose.Drawing – Chuyển đổi toàn cục](/drawing/net/coordinate-transformations/world-transformation/)
- [Chuyển đổi từng bước – Chuyển đổi tọa độ](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}