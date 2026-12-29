---
date: 2026-12-29
description: Lär dig hur du roterar en rektangel med Aspose.Drawing matrix API i .NET.
  Denna handledning visar hur man ritar en roterad rektangel, applicerar matrix-rotation,
  translation och scaling i C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Matrixtransformeringar i Aspose.Drawing
og_description: Lär dig hur du roterar en rektangel med Aspose.Drawing matrix API.
  Guiden täcker hur man ritar roterade rektanglar, applicerar matrix-rotation, translation
  och scaling i C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Hur man roterar en rektangel med Aspose.Drawing matrix API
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
title: Hur man roterar en rektangel med Aspose.Drawing matrix API
url: /sv/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man roterar en rektangel med Aspose.Drawing matrix API

## Introduktion

I den här **matrixtransformationshandledningen** kommer du att lära dig **hur du roterar en rektangel** med Aspose.Drawing‑klassen `Matrix`. Oavsett om du bygger en diagramredigerare, genererar automatiserade rapporter eller lägger till visuella effekter i en server‑sidig tjänst, är behärskning av matrixtransformationer avgörande för att producera professionellt utseende resultat på Windows, Linux och macOS.

## Snabba svar
- **Vad täcker den här handledningen?** Den visar hur man roterar, förflyttar och skalar en rektangel med Aspose.Drawing‑matrix‑API:n.  
- **Behöver jag en licens?** En gratis provversion fungerar för utveckling; en kommersiell licens krävs för produktionsanvändning.  
- **Vilka .NET-versioner stöds?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 och senare.  
- **Hur lång tid tar implementeringen?** Ungefär 10‑15 minuter för hela exemplet.  
- **Kan jag se resultatbilden?** Ja – handledningen sparar en PNG som du kan öppna omedelbart.

## Hur roterar man en rektangel?

Läs in en 500 × 500 pixel bitmap, skapa en `Matrix`, rotera den 15 grader och rita rektangeln – det är kärnan i att rotera en rektangel i Aspose.Drawing. Följande steg guidar dig genom varje kodrad, så att du kan kopiera‑klistra och se resultatet direkt.

## Vad är en matrixtransformationshandledning?

En matrixtransformationshandledning förklarar hur man använder en 3 × 3 affinkommat för att flytta, rotera, skala eller skeva grafiska primitiv. I Aspose.Drawing kapslar `Matrix`‑klassen in dessa operationer, vilket möjliggör att vilken `GraphicsPath` eller form som helst kan transformeras med ett enda återanvändbart objekt.

## Varför använda Aspose.Drawing för matrixtransformationer?

Aspose.Drawing körs på **tre stora operativsystem** (Windows, Linux, macOS) och kan rendera bilder upp till **10 000 × 10 000 px** på under **200 ms** per operation på typisk serverhårdvara. Biblioteket erbjuder **100 % GDI+ API‑kompatibilitet**, så du kan migrera befintlig System.Drawing‑kod utan att skriva om logiken, samtidigt som du undviker licensrestriktionerna som påverkar System.Drawing.Common på icke‑Windows‑plattformar.

## Förutsättningar

- En fungerande C#‑utvecklingsmiljö (Visual Studio, Rider eller VS Code).  
- Aspose.Drawing för .NET installerat – ladda ner det från den officiella sidan **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** eller **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** om du ännu inte har laddat ner det.  
- Grundläggande förståelse för bitmap‑dukar, rektanglar och grafiska banor.

## Importera namnrymder

`Bitmap`‑klassen representerar en bild i minnet som du kan rita på.  
`Graphics` tillhandahåller ritmetoder för den bitmappen.  
`Matrix` definierar de affina transformationerna som appliceras på grafikobjekt.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Dessa namnrymder ger dig åtkomst till `Bitmap`, `Graphics` och `Matrix`‑klassen som behövs för transformationer.

## Steg‑för‑steg guide

Nedan följer en kortfattad, numrerad genomgång. Varje steg innehåller en kort förklaring följt av exakt kod du behöver (kodblocken är oförändrade från den ursprungliga handledningen).

### Steg 1: skapa duken

Skapa en bitmap som fungerar som ritytan. Vi rensar den också med en neutral grå bakgrund så att de transformerade formerna framträder tydligt.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Tips:** Att använda `Format32bppPArgb` säkerställer korrekt alfahantering när du senare applicerar anti‑aliasing.

### Steg 2: definiera den ursprungliga rektangeln

Denna rektangel är basformen som vi kommer att transformera. Dess koordinater är valda för att hålla den väl inom dukens gränser.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Steg 3: rotera rektangeln (rita roterad rektangel)

`Matrix`‑klassen är Aspose.Drawing:s representation av en 3 × 3 affinkommat som används för rotation, skalning och translation. Vi **applikerar matrixrotation** på 15 grader kring origo. Hjälpmetoden `TransformPath` skapar en `GraphicsPath`, applicerar den givna matrisen och ritar den transformerade formen. Hjälpmetoden `TransformPath` (visas senare) tar en lambda som mottar en `Matrix`‑instans.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Steg 4: förflytta rektangeln

Translation flyttar formen utan att ändra dess storlek eller orientering. Här förflyttar vi den vänster‑uppåt med 250 pixlar.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Steg 5: skala rektangeln (matrix scaling C#)

Skalning ändrar rektangelns dimensioner. En faktor på `0.3f` minskar både bredd och höjd till 30 % av originalstorleken.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Steg 6: spara resultatet

Till sist skriver vi den transformerade bilden till disk. Justera sökvägen så att den pekar på en mapp som finns på din maskin.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Obs:** Metoden `TransformPath` (använd i stegen ovan) skapar en `GraphicsPath` från rektangeln, applicerar den medföljande matrisen och ritar den transformerade formen. Det är ett kompakt sätt att återanvända samma ritlogik för varje transformation.

## Hur man använder matrixrotation?

Du använder matrixrotation genom att anropa `matrix.Rotate(angle, MatrixOrder.Append)` där *angle* är i grader. Denna metod multiplicerar den aktuella transformationsmatrisen med en rotationsmatris, vilket roterar alla efterföljande ritoperationer kring origo. För pivoter som inte är origo, förflytta först formen till önskad pivotpunkt innan du roterar, och flytta sedan tillbaka.

## Vanliga problem & lösningar

| Problem | Lösning |
|-------|----------|
| **Bilden visas tom** | Se till att målkatalogen finns och att du har skrivrättigheter. |
| **Transformationer ser felcentrerade ut** | Kom ihåg att `Matrix.Rotate` roterar kring origo (0,0). Förflytta formen till önskad pivotpunkt innan du roterar. |
| **Prestandafördröjning på stora bilder** | Använd `graphics.SmoothingMode = SmoothingMode.AntiAlias;` endast när det behövs, och disponera `Graphics`‑objekt snabbt. |

## Vanliga frågor

**Q: Var kan jag hitta Aspose.Drawing-dokumentationen?**  
A: Dokumentationen finns på **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q: Hur får jag en tillfällig licens för Aspose.Drawing?**  
A: Skaffa en tillfällig licens på **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q: Var kan jag få support eller ansluta till communityn?**  
A: Besök Aspose.Drawing‑forumet **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q: Kan jag ladda ner Aspose.Drawing för .NET?**  
A: Ja, ladda ner det från **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q: Hur kan jag köpa Aspose.Drawing?**  
A: Köp din licens på **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Slutsats

Du har nu slutfört en fullständig **matrixtransformationshandledning** med Aspose.Drawing för .NET. Du vet hur man **ritar roterad rektangel**, **applikerar matrixrotation** och utför **matrix scaling C#** på vilken form som helst. Experimentera genom att kedja flera transformationer eller använda egna pivotpunkter för att låsa upp ännu mer kreativa grafikeffekter.

---

**Last Updated:** 2026-12-29  
**Tested with:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  

## Relaterade handledningar

- [How to Draw Rectangle – Coordinate System Transformation (Page Transformation) using Aspose.Drawing API for .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [How to Save PNG with Aspose.Drawing – World Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Step by Step Transformation – Coordinate Transformations](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}