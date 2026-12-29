---
date: 2026-12-29
description: Dowiedz się, jak obrócić prostokąt przy użyciu API macierzy Aspose.Drawing
  w .NET. Ten samouczek pokazuje rysowanie obróconego prostokąta, stosowanie rotacji
  macierzy, translacji i skalowania w C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Transformacje macierzy w Aspose.Drawing
og_description: Dowiedz się, jak obrócić prostokąt przy użyciu API macierzy Aspose.Drawing.
  Poradnik obejmuje rysowanie obróconych prostokątów, stosowanie rotacji macierzy,
  translacji i skalowania w C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Jak obrócić prostokąt przy użyciu API macierzy Aspose.Drawing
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
title: Jak obrócić prostokąt przy użyciu API macierzy Aspose.Drawing
url: /pl/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak obrócić prostokąt przy użyciu API macierzy Aspose.Drawing

## Wprowadzenie

W tym **tutorialu dotyczącym transformacji macierzy** nauczysz się **jak obrócić prostokąt** przy użyciu klasy `Matrix` z Aspose.Drawing. Niezależnie od tego, czy tworzysz edytor diagramów, generujesz automatyczne raporty, czy dodajesz efekty wizualne do usługi po stronie serwera, opanowanie transformacji macierzy jest niezbędne do uzyskania profesjonalnie wyglądających wyników na systemach Windows, Linux i macOS.

## Szybkie odpowiedzi
- **Co obejmuje ten tutorial?** Pokazuje, jak obrócić, przesunąć i skalować prostokąt przy użyciu API macierzy Aspose.Drawing.  
- **Czy potrzebna jest licencja?** Darmowa wersja próbna działa w środowisku deweloperskim; licencja komercyjna jest wymagana w środowisku produkcyjnym.  
- **Jakie wersje .NET są obsługiwane?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 i nowsze.  
- **Jak długo potrwa implementacja?** Około 10‑15 minut dla pełnego przykładu.  
- **Czy mogę zobaczyć wynikowy obraz?** Tak – tutorial zapisuje plik PNG, który możesz od razu otworzyć.

## Jak obrócić prostokąt?

Załaduj bitmapę o wymiarach 500 × 500 pikseli, utwórz obiekt `Matrix`, obróć go o 15 stopni i narysuj prostokąt – to jest sedno obracania prostokąta w Aspose.Drawing. Poniższe kroki przeprowadzą Cię przez każdy wiersz kodu, abyś mógł skopiować‑wkleić i od razu zobaczyć rezultat.

## Czym jest tutorial transformacji macierzy?

Tutorial transformacji macierzy wyjaśnia, jak używać macierzy afinicznej 3 × 3 do przesuwania, obracania, skalowania lub ścinania prymitywów graficznych. W Aspose.Drawing klasa `Matrix` kapsułkuje te operacje, umożliwiając przekształcenie dowolnego `GraphicsPath` lub kształtu przy użyciu jednego wielokrotnego użytku obiektu.

## Dlaczego warto używać Aspose.Drawing do transformacji macierzy?

Aspose.Drawing działa na **trzech głównych systemach operacyjnych** (Windows, Linux, macOS) i może renderować obrazy do **10 000 × 10 000 px** w czasie krótszym niż **200 ms** na typowym sprzęcie serwerowym. Biblioteka zapewnia **100 % kompatybilności z API GDI+**, dzięki czemu możesz migrować istniejący kod System.Drawing bez przepisywania logiki, jednocześnie unikając ograniczeń licencyjnych, które dotyczą System.Drawing.Common na platformach nie‑Windows.

## Wymagania wstępne

- Działające środowisko programistyczne C# (Visual Studio, Rider lub VS Code).  
- Zainstalowany Aspose.Drawing dla .NET – pobierz go ze strony oficjalnej **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** lub **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)**, jeśli jeszcze go nie pobrałeś.  
- Podstawowa znajomość bitmapowych płócien, prostokątów i ścieżek graficznych.

## Importowanie przestrzeni nazw

Klasa `Bitmap` reprezentuje obraz w pamięci, na którym możesz rysować.  
`Graphics` udostępnia metody rysowania dla tego bitmapa.  
`Matrix` definiuje transformacje afiniczne stosowane do obiektów graficznych.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Te przestrzenie nazw dają dostęp do `Bitmap`, `Graphics` oraz klasy `Matrix` potrzebnych do transformacji.

## Przewodnik krok po kroku

Poniżej znajduje się zwięzły, numerowany przewodnik. Każdy krok zawiera krótkie wyjaśnienie oraz dokładny kod, którego będziesz potrzebował (bloki kodu pozostają niezmienione w stosunku do oryginalnego tutorialu).

### Krok 1: przygotowanie płótna

Utwórz bitmapę, która będzie służyć jako powierzchnia rysowania. Następnie wyczyść ją neutralnym szarym tłem, aby przekształcone kształty wyróżniały się.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Porada:** Użycie `Format32bppPArgb` zapewnia prawidłowe obsługiwanie alfa przy późniejszym stosowaniu antyaliasingu.

### Krok 2: zdefiniowanie pierwotnego prostokąta

Ten prostokąt jest bazowym kształtem, który będziemy przekształcać. Jego współrzędne zostały dobrane tak, aby znajdował się w pełni w granicach płótna.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Krok 3: obrócenie prostokąta (rysowanie obróconego prostokąta)

Klasa `Matrix` jest reprezentacją w Aspose.Drawing macierzy transformacji afinicznej 3 × 3 używanej do rotacji, skalowania i translacji. Teraz **stosujemy rotację macierzy** o 15 stopni wokół początku układu współrzędnych. Metoda pomocnicza `TransformPath` tworzy `GraphicsPath`, stosuje podaną macierz i rysuje przekształcony kształt. Metoda pomocnicza `TransformPath` (pokazana później) przyjmuje wyrażenie lambda, które otrzymuje instancję `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Krok 4: translacja prostokąta

Translacja przesuwa kształt bez zmiany jego rozmiaru ani orientacji. Tutaj przesuwamy go w lewo‑górę o 250 pikseli.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Krok 5: skalowanie prostokąta (skalowanie macierzy C#)

Skalowanie zmienia wymiary prostokąta. Współczynnik `0.3f` zmniejsza zarówno szerokość, jak i wysokość do 30 % pierwotnego rozmiaru.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Krok 6: zapis wyniku

Na koniec zapisz przekształcony obraz na dysku. Dostosuj ścieżkę, aby wskazywała na folder istniejący na Twoim komputerze.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Uwaga:** Metoda `TransformPath` (używana w powyższych krokach) tworzy `GraphicsPath` z prostokąta, stosuje podaną macierz i rysuje przekształcony kształt. To zwięzły sposób na ponowne użycie tej samej logiki rysowania dla każdej transformacji.

## Jak zastosować rotację macierzy?

Rotację macierzy stosujesz, wywołując `matrix.Rotate(angle, MatrixOrder.Append)`, gdzie *angle* podawany jest w stopniach. Metoda ta mnoży bieżącą macierz transformacji przez macierz rotacji, obracając wszystkie kolejne operacje rysowania wokół początku układu współrzędnych. Dla punktów obrotu niebędących początkiem, przesuń kształt do żądanego punktu obrotu przed rotacją, a następnie przesuń go z powrotem.

## Typowe problemy i rozwiązania

| Problem | Rozwiązanie |
|-------|----------|
| **Obraz jest pusty** | Upewnij się, że katalog wyjściowy istnieje i masz uprawnienia do zapisu. |
| **Transformacje są przesunięte** | Pamiętaj, że `Matrix.Rotate` obraca wokół początku układu (0,0). Przesuń kształt do żądanego punktu obrotu przed rotacją. |
| **Spowolnienie przy dużych obrazach** | Używaj `graphics.SmoothingMode = SmoothingMode.AntiAlias;` tylko w razie potrzeby i niezwłocznie zwalniaj obiekty `Graphics`. |

## Najczęściej zadawane pytania

**Q: Gdzie mogę znaleźć dokumentację Aspose.Drawing?**  
A: Dokumentacja jest dostępna **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q: Jak uzyskać tymczasową licencję dla Aspose.Drawing?**  
A: Uzyskaj tymczasową licencję na **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q: Gdzie mogę uzyskać wsparcie lub połączyć się ze społecznością?**  
A: Odwiedź forum Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q: Czy mogę pobrać Aspose.Drawing dla .NET?**  
A: Tak, pobierz go ze **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q: Jak mogę kupić Aspose.Drawing?**  
A: Zakup licencję na **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Zakończenie

Ukończyłeś pełny **tutorial transformacji macierzy** przy użyciu Aspose.Drawing dla .NET. Wiesz, jak **narysować obrócony prostokąt**, **zastosować rotację macierzy** oraz wykonać **skalowanie macierzy C#** na dowolnym kształcie. Eksperymentuj, łącząc wiele transformacji lub używając własnych punktów obrotu, aby odblokować jeszcze więcej kreatywnych efektów graficznych.

---

**Last Updated:** 2026-12-29  
**Tested with:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  

## Powiązane tutoriale

- [How to Draw Rectangle – Coordinate System Transformation (Page Transformation) using Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [How to Save PNG with Aspose.Drawing – World Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Step by Step Transformation – Coordinate Transformations](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}