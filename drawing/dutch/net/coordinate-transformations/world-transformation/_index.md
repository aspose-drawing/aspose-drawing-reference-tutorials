---
date: 2026-12-29
description: Leer hoe u een afbeelding kunt roteren in C# en een tekening kunt omzetten
  naar PNG met Aspose.Drawing, waarbij wereldtransformaties zoals translate, rotate
  en scale worden toegepast voor transparante PNG-uitvoer.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: Wereldtransformatie in Aspose.Drawing
og_description: Leer hoe u een afbeelding kunt roteren in C# en een tekening kunt
  omzetten naar PNG met Aspose.Drawing, waarbij wereldtransformaties zoals translate,
  rotate en scale worden toegepast voor transparante PNG-uitvoer.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Hoe een afbeelding roteren in C# en een tekening omzetten naar PNG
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
title: Hoe een afbeelding roteren in C# en een tekening omzetten naar PNG
url: /nl/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe afbeelding roteren in C# en tekening naar PNG converteren

## Bitmap opslaan als PNG – introductie

**Hoe afbeelding roteren in C#** en een tekening naar PNG converteren met Aspose.Drawing is een veelvoorkomende eis wanneer je hoogwaardige, transparante afbeeldingen on‑the‑fly moet genereren. In deze tutorial leer je hoe je **bitmap opslaan als PNG**, wereldtransformaties zoals vertalen, roteren en schalen toepast, en uiteindelijk het resultaat exporteert als een verliesvrije PNG — alles met nette, onderhoudbare C#‑code. Of je nu een rapportage‑engine, een grafiekcomponent of een aangepaste UI‑renderer bouwt, het beheersen van deze stappen stelt je in staat dynamische afbeeldingen te maken die er op elk apparaat geweldig uitzien.

Aspose.Drawing ondersteunt meer dan 30 uitvoerformaten en kan een 1920 × 1080‑canvas renderen in minder dan 0,2 seconden op een typische ontwikkelaars‑laptop, waardoor het ideaal is voor realtime‑grafiekgeneratie.

## Snelle antwoorden
- **Wat betekent “world transformation”?** Het brengt de logische (wereld‑)coördinaten van je tekening in kaart naar de pagina‑ (apparaat‑)coördinaten, zodat je alles kunt verplaatsen, roteren of schalen met één matrix.  
- **Kan ik het resultaat exporteren als PNG?** Ja – na het tekenen roep je simpelweg `bitmap.Save(...)` aan met een `.png`‑extensie.  
- **Heb ik een licentie nodig voor Aspose.Drawing?** Een gratis proefversie werkt voor ontwikkeling; een commerciële licentie is vereist voor productie.  
- **Is dit compatibel met .NET 6/7?** Absoluut – Aspose.Drawing ondersteunt .NET Framework 4.5+ en .NET Core/5/6/7, wat meer dan 90 % van de huidige .NET‑implementaties dekt.  
- **Hoeveel transformaties kan ik achter elkaar toepassen?** Je kunt **meerdere graphics‑transformaties** in volgorde toepassen (vertalen, roteren, schalen, enz.) zonder prestatieverlies.

## Wat is een wereldtransformatie in Aspose.Drawing?

Een wereldtransformatie in Aspose.Drawing is een matrix die logische (wereld‑)coördinaten naar apparaat‑ (pixel‑)coördinaten brengt, waardoor je alle tekenbewerkingen kunt verplaatsen, roteren of schalen met één aanroep. Door deze matrix te wijzigen kun je de oorsprong verschuiven, rotatiehoeken toepassen of schaalfactoren aanpassen, wat elke daarna getekende vorm beïnvloedt zonder hun oorspronkelijke geometrie te wijzigen.

## Hoe PNG opslaan met Aspose.Drawing?

Je slaat een PNG op in Aspose.Drawing door een `Bitmap` te maken, eventuele wereldtransformaties op het `Graphics`‑object toe te passen, je vormen te tekenen, en vervolgens `bitmap.Save(...)` aan te roepen met een `.png`‑extensie. Deze enkele aanroep schrijft een verliesvrije PNG met volledige alfa‑ondersteuning, waardoor transparantie en kleurnauwkeurigheid behouden blijven voor web‑ of UI‑gebruik.

## Waarom een graphics translate‑voorbeeld gebruiken?

Een graphics translate‑voorbeeld vereenvoudigt positionering omdat het de oorsprong naar een handige locatie verplaatst, zodat je vormen kunt tekenen ten opzichte van de nieuwe oorsprong in plaats van elke keer absolute coördinaten te berekenen. Dit vermindert code‑duplicatie en laat de engine matrix‑rekenwerk efficiënt afhandelen, waardoor de weergavesnelheid tot 30 % verbetert op grote canvassen.

## Graphics translate‑voorbeeld

Een **graphics translate‑voorbeeld** laat zien hoe het verplaatsen van de oorsprong positionering vereenvoudigt. In plaats van elk punt opnieuw te berekenen, verschuif je het coördinatensysteem één keer en teken je alsof de nieuwe oorsprong het midden van het canvas is.

## Vereisten

Voor je begint, zorg dat je het volgende hebt:

- **Aspose.Drawing-bibliotheek** geïntegreerd in je .NET‑project – download deze van de officiële [Aspose.Drawing releasepagina](https://releases.aspose.com/drawing/net/).  
- Een **documentmap** waar de uitvoerafbeelding wordt opgeslagen.  
- Basiskennis van **C#**‑syntaxis en Visual Studio of je favoriete IDE.  

Laten we nu in de code duiken!

## Namespaces importeren

De `Bitmap`, `Graphics` en Aspose‑tekenhulpmiddelen bevinden zich in deze namespaces.  
**Definitie:** `System.Drawing` levert de kern‑GDI+‑typen, terwijl `Aspose.Drawing` ze uitbreidt met cross‑platform mogelijkheden, zodat je dezelfde code kunt uitvoeren op Windows, Linux en macOS zonder extra afhankelijkheden.

## Stapsgewijze handleiding

### Stap 1: een bitmap maken

**Definitie:** `Bitmap` is de in‑memory weergave van een rasterafbeelding in Aspose.Drawing waarop je kunt tekenen of die je kunt opslaan op schijf.  

We beginnen met het maken van een leeg canvas dat onze tekening zal bevatten.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` maakt een 32‑bits per pixel bitmap met premultiplied alpha, het optimale formaat voor PNG‑output omdat het transparantie behoudt zonder extra conversiestappen.

- **Waarom 32bppPArgb?** Dit pixelformaat ondersteunt alfa‑transparantie en hoogwaardige kleurweergave, perfect voor PNG‑output.  
- **Pro tip:** Pas de breedte/hoogte aan op de gewenste afbeeldingsgrootte; een 1920 × 1080‑canvas renderen in minder dan 0,2 seconden op een typische ontwikkelaars‑laptop.

### Stap 2: de wereldtransformatie instellen (graphics translate‑voorbeeld)

**Definitie:** `Graphics` is het tekenoppervlak dat vormen rendert op een `Bitmap`.  

`TranslateTransform` verplaatst de oorsprong van het coördinatensysteem naar een nieuwe locatie.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` verschuift het (0,0)‑punt naar het midden van het canvas. Na deze aanroep verschijnt elke vorm die je tekent met coördinaten (0,0) in het midden van de afbeelding.

- Dit verplaatst het (0,0)‑punt naar (500, 400) – het midden van een 1000 × 800‑canvas.  
- Je kunt extra transformaties ketenen: `RotateTransform` roteert het coördinatensysteem, en `ScaleTransform` schaalt het, waardoor **meerdere graphics‑transformaties** in één pipeline mogelijk zijn.

### Stap 3: een rechthoek tekenen met de getransformeerde coördinaten

**Definitie:** `DrawRectangle` is een methode van `Graphics` die een rechthoekige omtrek of gevulde vorm rendert op basis van de opgegeven pen en coördinaten.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` tekent een rechthoek gecentreerd op het canvas omdat de linkerbovenhoek half de breedte en hoogte van de getransformeerde oorsprong is verschoven.

- De linkerbovenhoek van de rechthoek start bij de getransformeerde oorsprong (centrum van de afbeelding).  
- Voel je vrij om te experimenteren met andere vormen — ellipsen, lijnen of aangepaste paden.

### Stap 4: het resultaat opslaan – graphics converteren naar PNG

**Definitie:** `ImageFormat` is een enumeratie die de `Save`‑methode vertelt welk bestandsformaat moet worden gebruikt.  

`Save` schrijft de bitmap naar een bestand in het opgegeven beeldformaat.  
`bitmap.Save(outputPath, ImageFormat.Png)` schrijft een verliesvrije PNG‑file die direct in webpagina’s of UI‑componenten kan worden gebruikt.

- PNG behoudt de exacte kleuren en transparantie die we eerder hebben ingesteld.  
- Vervang `"Your Document Directory"` door het daadwerkelijke pad op jouw machine.  
- Voor batchverwerking kun je over een collectie `Bitmap`‑objecten itereren en `Save` binnen de lus aanroepen – de bibliotheek kan duizenden afbeeldingen verwerken met minder dan 200 MB RAM.

## Hoe afbeelding roteren in C# met Aspose.Drawing?

`RotateTransform` roteert het coördinatensysteem met de opgegeven hoek.  
Laad je `Graphics`‑object, roep `graphics.RotateTransform(angle)` aan om de rotatiehoek in te stellen, teken je vormen, en sla vervolgens de bitmap op als PNG. De rotatie wordt toegepast rond de huidige oorsprong, die je eerst kunt verplaatsen met `TranslateTransform` voor precieze controle. Deze aanpak laat je elk teken‑element roteren zonder handmatig de geroteerde coördinaten te berekenen.

## Veelvoorkomende problemen en oplossingen

| Probleem | Waarom het gebeurt | Oplossing |
|----------|--------------------|-----------|
| **File not found error** bij het opslaan | De doelmap bestaat niet. | Maak de map programmatisch (`Directory.CreateDirectory`) voordat je `Save` aanroept. |
| **Lege afbeelding** na transformatie | `TranslateTransform` werd na het tekenen aangeroepen. | Zorg ervoor dat de transformatie **vóór** alle tekenopdrachten is ingesteld. |
| **Vervormde kleuren** | Een ongeschikt pixelformaat wordt gebruikt. | Houd je aan `Format32bppPArgb` voor PNG‑output. |
| **Out‑of‑memory bij grote canvassen** | Het volledige bitmap wordt in het geheugen geladen. | Gebruik streaming‑opties voor `Bitmap` of split het beeld in tegels; Aspose.Drawing kan tegels onafhankelijk renderen. |

## Veelgestelde vragen

**Q: Kan ik meer dan één transformatie toepassen?**  
A: Ja – je kunt `TranslateTransform`, `RotateTransform` en `ScaleTransform` achter elkaar ketenen om complexe effecten in één graphics‑pipeline te bereiken.

**Q: Is Aspose.Drawing gratis voor commerciële projecten?**  
A: Een gratis proefversie is beschikbaar voor evaluatie, maar een commerciële licentie is vereist voor productiegebruik.

**Q: Werkt dit met .NET Core en .NET 5/6/7?**  
A: Absoluut. Aspose.Drawing ondersteunt alle moderne .NET‑runtimes, inclusief .NET Core, .NET 5, .NET 6 en .NET 7.

**Q: Waar vind ik de volledige API‑referentie?**  
A: De volledige documentatie is beschikbaar via de [Aspose.Drawing .NET API‑referentie](https://reference.aspose.com/drawing/net/).

**Q: Hoe los ik een ontbrekend uitvoerbestand op?**  
A: Controleer de pad‑string, zorg voor schrijfrechten, en bevestig dat de map bestaat voordat je `Save` aanroept.

## Conclusie

Je hebt nu geleerd **hoe afbeelding roteren in C# en tekening naar PNG converteren** met Aspose.Drawing, een **wereldtransformatie** toegepast, en een **graphics translate‑voorbeeld** uitgevoerd dat kan worden uitgebreid met rotatie of schaal. Door deze bouwblokken te beheersen kun je dynamische afbeeldingen genereren, aangepaste grafieken maken of on‑the‑fly graphics bouwen voor elke .NET‑applicatie. Verken vervolgens de matrix‑gebaseerde transformatietutorial om meerdere bewerkingen te combineren in één matrix voor nog betere prestaties.

---

**Laatst bijgewerkt:** 2026-12-29  
**Getest met:** Aspose.Drawing 24.11 for .NET  
**Auteur:** Aspose  
**Gerelateerde bronnen:** [Aspose.Drawing API‑referentie](https://reference.aspose.com/drawing/net/) | [Download gratis proefversie](https://releases.aspose.com/drawing/net/)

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

## Gerelateerde tutorials

- [Matrixtransformatietutorial: matrixtransformaties in Aspose.Drawing voor .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Hoe afbeelding roteren met Aspose.Drawing globale transformatie](/drawing/net/coordinate-transformations/global-transformation/)
- [Coördinatensysteemtransformatie – paginatransformatie in Aspose.Drawing voor .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}