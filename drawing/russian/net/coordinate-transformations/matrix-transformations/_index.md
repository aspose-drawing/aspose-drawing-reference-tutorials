---
date: 2026-12-29
description: Узнайте, как повернуть прямоугольник, используя Aspose.Drawing matrix
  API в .NET. Этот учебник показывает, как нарисовать повернутый прямоугольник, применяя
  матричное вращение, трансляцию и масштабирование в C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Матричные преобразования в Aspose.Drawing
og_description: Узнайте, как повернуть прямоугольник, используя Aspose.Drawing matrix
  API. Руководство охватывает рисование повернутых прямоугольников, применение матричного
  вращения, трансляции и масштабирования в C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Как повернуть прямоугольник с помощью Aspose.Drawing matrix API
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
title: Как повернуть прямоугольник с помощью Aspose.Drawing matrix API
url: /ru/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как вращать прямоугольник с помощью API матрицы Aspose.Drawing

## Введение

В этом **уроке по преобразованиям матрицы** вы узнаете, **как вращать прямоугольник** с помощью класса `Matrix` из Aspose.Drawing. Независимо от того, создаёте ли вы редактор диаграмм, генерируете автоматические отчёты или добавляете визуальные эффекты в серверный сервис, владение преобразованиями матрицы необходимо для получения профессионального результата на Windows, Linux и macOS.

## Быстрые ответы
- **Что покрывает данный урок?** Показано, как вращать, перемещать и масштабировать прямоугольник с помощью API матрицы Aspose.Drawing.  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для разработки; для продакшн‑использования требуется коммерческая лицензия.  
- **Какие версии .NET поддерживаются?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 и новее.  
- **Сколько времени займет реализация?** Около 10‑15 минут для полного примера.  
- **Можно ли увидеть результирующее изображение?** Да – урок сохраняет PNG, который можно сразу открыть.

## Как вращать прямоугольник?

Загрузите bitmap размером 500 × 500 пикселей, создайте `Matrix`, поверните её на 15 градусов и нарисуйте прямоугольник – это суть вращения прямоугольника в Aspose.Drawing. Ниже перечислены шаги, которые подробно объясняют каждую строку кода, чтобы вы могли скопировать‑вставить и сразу увидеть результат.

## Что такое урок по преобразованиям матрицы?

Урок по преобразованиям матрицы объясняет, как использовать 3 × 3 аффинную матрицу для перемещения, вращения, масштабирования или сдвига графических примитивов. В Aspose.Drawing класс `Matrix` инкапсулирует эти операции, позволяя любому `GraphicsPath` или фигуре преобразовываться с помощью одного переиспользуемого объекта.

## Почему стоит использовать Aspose.Drawing для преобразований матрицы?

Aspose.Drawing работает на **трёх основных операционных системах** (Windows, Linux, macOS) и может отрисовывать изображения до **10 000 × 10 000 px** менее чем за **200 мс** за операцию на типичном серверном оборудовании. Библиотека обеспечивает **100 % совместимость с API GDI+**, поэтому вы можете мигрировать существующий код System.Drawing без переписывания логики, одновременно избегая ограничений лицензирования, которые влияют на System.Drawing.Common на платформах, отличных от Windows.

## Требования

- Рабочая среда разработки C# (Visual Studio, Rider или VS Code).  
- Aspose.Drawing for .NET установлен – скачайте его с официального сайта **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** или **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)**, если вы ещё не загрузили.  
- Базовое понимание bitmap‑канвы, прямоугольников и графических путей.

## Импорт пространств имён

Класс `Bitmap` представляет изображение в памяти, на которое можно рисовать.  
`Graphics` предоставляет методы рисования для этого bitmap.  
`Matrix` определяет аффинные преобразования, применяемые к графическим объектам.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Эти пространства имён дают доступ к `Bitmap`, `Graphics` и классу `Matrix`, необходимым для преобразований.

## Пошаговое руководство

Ниже представлена краткая, нумерованная последовательность. Каждый шаг включает короткое объяснение и точный код, который вам понадобится (блоки кода остаются без изменений).

### Шаг 1: подготовка холста

Создайте bitmap, который будет служить поверхностью для рисования. Мы также очистим его нейтральным серым фоном, чтобы преобразованные фигуры выделялись.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Совет:** Использование `Format32bppPArgb` обеспечивает корректную работу альфа‑канала при последующем применении сглаживания.

### Шаг 2: определение исходного прямоугольника

Этот прямоугольник – базовая фигура, которую мы будем преобразовывать. Его координаты выбраны так, чтобы он находился полностью внутри границ холста.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Шаг 3: вращение прямоугольника (нарисовать вращённый прямоугольник)

Класс `Matrix` в Aspose.Drawing представляет 3 × 3 аффинную матрицу, используемую для вращения, масштабирования и трансляции. Теперь мы **применяем вращение матрицы** на 15 градусов вокруг начала координат. Вспомогательный метод `TransformPath` создаёт `GraphicsPath`, применяет переданную матрицу и рисует преобразованную фигуру. Вспомогательный метод `TransformPath` (показан ниже) принимает лямбда‑выражение, получающее экземпляр `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Шаг 4: перемещение прямоугольника

Трансляция перемещает фигуру без изменения её размеров или ориентации. Здесь мы сдвигаем её влево‑вверх на 250 пикселей.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Шаг 5: масштабирование прямоугольника (matrix scaling C#)

Масштабирование изменяет размеры прямоугольника. Коэффициент `0.3f` уменьшает как ширину, так и высоту до 30 % от исходных размеров.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Шаг 6: сохранение результата

Наконец, запишите преобразованное изображение на диск. Отредактируйте путь, чтобы он указывал на существующую папку на вашем компьютере.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Примечание:** Метод `TransformPath` (используемый в шагах выше) создаёт `GraphicsPath` из прямоугольника, применяет переданную матрицу и рисует преобразованную фигуру. Это компактный способ переиспользовать одну и ту же логику рисования для каждого преобразования.

## Как применить вращение матрицы?

Вращение матрицы выполняется вызовом `matrix.Rotate(angle, MatrixOrder.Append)`, где *angle* задаётся в градусах. Этот метод умножает текущую матрицу преобразования на матрицу вращения, вращая все последующие операции рисования вокруг начала координат. Для вращения вокруг точки, отличной от начала, сначала переместите фигуру к нужной точке поворота, выполните вращение, затем верните её обратно.

## Распространённые проблемы и решения

| Проблема | Решение |
|----------|---------|
| **Изображение пустое** | Убедитесь, что каталог вывода существует и у вас есть права записи. |
| **Преобразования смещены от центра** | Помните, что `Matrix.Rotate` вращает вокруг начала координат (0,0). Переместите фигуру к нужной точке поворота перед вращением. |
| **Падение производительности при больших изображениях** | Используйте `graphics.SmoothingMode = SmoothingMode.AntiAlias;` только при необходимости и своевременно освобождайте объекты `Graphics`. |

## Часто задаваемые вопросы

**В: Где найти документацию Aspose.Drawing?**  
О: Документация доступна в **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**В: Как получить временную лицензию для Aspose.Drawing?**  
О: Получите временную лицензию на **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**В: Где можно получить поддержку или связаться с сообществом?**  
О: Посетите форум Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**В: Можно ли скачать Aspose.Drawing для .NET?**  
О: Да, скачайте его со страницы **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**В: Как приобрести Aspose.Drawing?**  
О: Приобретите лицензию на **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Заключение

Вы завершили полный **урок по преобразованиям матрицы** с использованием Aspose.Drawing для .NET. Теперь вы умеете **рисовать вращённый прямоугольник**, **применять вращение матрицы** и выполнять **масштабирование матрицы C#** для любой фигуры. Поэкспериментируйте, комбинируя несколько преобразований или используя пользовательские точки поворота, чтобы открыть ещё больше возможностей для креативных графических эффектов.

---

**Последнее обновление:** 2026-12-29  
**Тестировано с:** Aspose.Drawing 24.11 for .NET  
**Автор:** Aspose  

## Связанные руководства

- [How to Draw Rectangle – Coordinate System Transformation (Page Transformation) using Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [How to Save PNG with Aspose.Drawing – World Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Step by Step Transformation – Coordinate Transformations](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}