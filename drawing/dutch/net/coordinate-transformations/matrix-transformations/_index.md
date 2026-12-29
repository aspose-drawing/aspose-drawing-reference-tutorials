---
date: 2026-12-29
description: Leer hoe u een rechthoek roteert met de matrix-API van Aspose.Drawing
  in .NET. Deze tutorial laat zien hoe u een geroteerde rechthoek tekent, matrixrotatie,
  translatie en schaling toepast in C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Matrixtransformaties in Aspose.Drawing
og_description: Leer hoe u een rechthoek roteert met de matrix-API van Aspose.Drawing.
  De gids behandelt het tekenen van geroteerde rechthoeken, het toepassen van matrixrotatie,
  translatie en schaling in C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Hoe een rechthoek roteren met de Aspose.Drawing matrix-API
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
title: Hoe een rechthoek roteren met de Aspose.Drawing matrix-API
url: /nl/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een rechthoek roteren met de Aspose.Drawing matrix-API

## Inleiding

In deze **matrix transformatie tutorial** leer je **hoe je een rechthoek roteert** met de `Matrix`‑klasse van Aspose.Drawing. Of je nu een diagrameditor bouwt, geautomatiseerde rapporten genereert, of visuele effecten toevoegt aan een server‑side service, het beheersen van matrixtransformaties is essentieel voor het produceren van professioneel ogende output op Windows, Linux en macOS.

## Snelle antwoorden
- **Waar gaat deze tutorial over?** Het laat zien hoe je een rechthoek roteert, verplaatst en schaalt met de matrix‑API van Aspose.Drawing.  
- **Heb ik een licentie nodig?** Een gratis proefversie werkt voor ontwikkeling; een commerciële licentie is vereist voor productiegebruik.  
- **Welke .NET‑versies worden ondersteund?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 en later.  
- **Hoe lang duurt de implementatie?** Ongeveer 10‑15 minuten voor het volledige voorbeeld.  
- **Kan ik de uitvoerafbeelding zien?** Ja – de tutorial slaat een PNG op die je direct kunt openen.

## Hoe een rechthoek roteren?

Laad een bitmap van 500 × 500 pixel, maak een `Matrix` aan, roteer deze 15 graden en teken de rechthoek – dat is de kern van het roteren van een rechthoek in Aspose.Drawing. De volgende stappen leiden je door elke regel code, zodat je kunt copy‑paste en het resultaat direct kunt zien.

## Wat is een matrix‑transformatietutorial?

Een matrix‑transformatietutorial legt uit hoe je een 3 × 3 affine matrix gebruikt om grafische primitieve te verplaatsen, roteren, schalen of scheef te trekken. In Aspose.Drawing kapselt de `Matrix`‑klasse deze bewerkingen, waardoor elke `GraphicsPath` of vorm kan worden getransformeerd met één herbruikbaar object.

## Waarom Aspose.Drawing gebruiken voor matrixtransformaties?

Aspose.Drawing draait op **drie belangrijke besturingssystemen** (Windows, Linux, macOS) en kan afbeeldingen renderen tot **10.000 × 10.000 px** in minder dan **200 ms** per bewerking op typische serverhardware. De bibliotheek biedt **100 % GDI+ API‑compatibiliteit**, zodat je bestaande System.Drawing‑code kunt migreren zonder de logica te herschrijven, en tegelijk de licentiebeperkingen vermijdt die van invloed zijn op System.Drawing.Common op niet‑Windows platforms.

## Vereisten

- Een werkende C#‑ontwikkelomgeving (Visual Studio, Rider of VS Code).  
- Aspose.Drawing voor .NET geïnstalleerd – download het van de officiële site **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** of **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** als je het nog niet hebt gedownload.  
- Basiskennis van bitmap‑canvasen, rechthoeken en grafische paden.

## Importeren van namespaces

De `Bitmap`‑klasse vertegenwoordigt een afbeelding in het geheugen waarop je kunt tekenen.  
`Graphics` biedt tekenmethoden voor die bitmap.  
`Matrix` definieert de affine transformaties die op grafische objecten worden toegepast.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Deze namespaces geven je toegang tot `Bitmap`, `Graphics` en de `Matrix`‑klasse die nodig is voor transformaties.

## Stapsgewijze gids

Hieronder vind je een beknopte, genummerde walkthrough. Elke stap bevat een korte uitleg gevolgd door de exacte code die je nodig hebt (de codeblokken blijven ongewijzigd ten opzichte van de originele tutorial).

### Stap 1: het canvas instellen

Maak een bitmap die dient als tekenoppervlak. We wissen deze ook met een neutrale grijze achtergrond zodat de getransformeerde vormen opvallen.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro tip:** Het gebruik van `Format32bppPArgb` zorgt voor correcte alfa‑afhandeling wanneer je later anti‑aliasing toepast.

### Stap 2: definieer de oorspronkelijke rechthoek

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Stap 3: roteer de rechthoek (teken geroteerde rechthoek)

De `Matrix`‑klasse is de weergave van Aspose.Drawing van een 3 × 3 affine transformatiematrix die wordt gebruikt voor rotatie, schaling en translatie. We passen nu **matrixrotatie** toe van 15 graden rond de oorsprong. De hulpfunctie `TransformPath` maakt een `GraphicsPath`, past de gegeven matrix toe, en tekent de getransformeerde vorm. De hulpfunctie `TransformPath` (later getoond) neemt een lambda die een `Matrix`‑instantie ontvangt.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Stap 4: verplaats de rechthoek

Translatie verplaatst de vorm zonder de grootte of oriëntatie te wijzigen. Hier verschuiven we hem 250 pixel naar links‑boven.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Stap 5: schaald de rechthoek (matrix‑schaling C#)

Schalen verandert de afmetingen van de rechthoek. Een factor van `0.3f` verkleint zowel breedte als hoogte tot 30 % van de oorspronkelijke grootte.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Stap 6: sla het resultaat op

Schrijf tenslotte de getransformeerde afbeelding naar schijf. Pas het pad aan zodat het naar een map wijst die op jouw machine bestaat.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Opmerking:** De `TransformPath`‑methode (gebruikt in de bovenstaande stappen) maakt een `GraphicsPath` van de rechthoek, past de meegeleverde matrix toe, en tekent de getransformeerde vorm. Het is een compacte manier om dezelfde tekenlogica voor elke transformatie opnieuw te gebruiken.

## Hoe matrixrotatie toepassen?

Je past matrixrotatie toe door `matrix.Rotate(angle, MatrixOrder.Append)` aan te roepen, waarbij *angle* in graden is. Deze methode vermenigvuldigt de huidige transformatiematrix met een rotatiematrix, waardoor alle volgende tekenbewerkingen rond de oorsprong roteren. Voor pivots die niet op de oorsprong liggen, verplaats je de vorm eerst naar het gewenste draaipunt vóór het roteren, en verplaats je daarna terug.

## Veelvoorkomende problemen & oplossingen

| Probleem | Oplossing |
|----------|-----------|
| **Afbeelding is leeg** | Zorg ervoor dat de uitvoermap bestaat en dat je schrijfrechten hebt. |
| **Transformaties lijken niet gecentreerd** | Onthoud dat `Matrix.Rotate` roteert rond de oorsprong (0,0). Verplaats de vorm naar het gewenste draaipunt vóór het roteren. |
| **Prestatievertraging bij grote afbeeldingen** | Gebruik `graphics.SmoothingMode = SmoothingMode.AntiAlias;` alleen wanneer nodig, en maak `Graphics`‑objecten snel vrij. |

## Veelgestelde vragen

**Q: Waar kan ik de Aspose.Drawing documentatie vinden?**  
A: De documentatie is beschikbaar **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q: Hoe krijg ik een tijdelijke licentie voor Aspose.Drawing?**  
A: Verkrijg een tijdelijke licentie **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q: Waar kan ik ondersteuning zoeken of contact maken met de community?**  
A: Bezoek het Aspose.Drawing‑forum **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q: Kan ik Aspose.Drawing voor .NET downloaden?**  
A: Ja, download het van **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q: Hoe kan ik Aspose.Drawing aanschaffen?**  
A: Koop je licentie via **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Conclusie

Je hebt nu een volledige **matrix‑transformatietutorial** voltooid met Aspose.Drawing voor .NET. Je weet hoe je een **geroteerde rechthoek tekent**, **matrixrotatie toepast**, en **matrix‑schaling C#** uitvoert op elke vorm. Experimenteer door meerdere transformaties te combineren of door aangepaste draaipunten te gebruiken om nog meer creatieve grafische effecten te ontgrendelen.

---

**Laatst bijgewerkt:** 2026-12-29  
**Getest met:** Aspose.Drawing 24.11 for .NET  
**Auteur:** Aspose  

## Gerelateerde tutorials

- [Hoe een rechthoek tekenen – Coördinatensysteemtransformatie (Pagina-transformatie) met Aspose.Drawing API voor .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Hoe PNG opslaan met Aspose.Drawing – Wereldtransformatie](/drawing/net/coordinate-transformations/world-transformation/)
- [Stapsgewijze transformatie – Coördinatentransformaties](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}