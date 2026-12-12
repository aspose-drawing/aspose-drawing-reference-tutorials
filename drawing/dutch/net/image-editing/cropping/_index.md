---
date: 2026-12-12
description: Leer hoe je afbeeldingen in batch kunt bijsnijden naar PNG met de Aspose.Drawing
  API, het cross‑platform alternatief voor System.Drawing voor .NET‑ontwikkelaars.
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: Tutorial voor het bijsnijden van afbeeldingen – Aspose.Drawing
og_description: Leer hoe je afbeeldingen in batch snel kunt bijsnijden naar PNG met
  Aspose.Drawing, het cross‑platform alternatief voor System.Drawing voor .NET‑ontwikkelaars.
  Volg stap‑voor‑stap instructies om meerdere bestanden efficiënt te verwerken.
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: Hoe afbeeldingen in batch bijsnijden naar PNG met Aspose.Drawing voor .NET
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
title: Hoe afbeeldingen in batch bijsnijden naar PNG met Aspose.Drawing voor .NET
url: /nl/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe afbeeldingen in batch bijsnijden naar PNG met Aspose.Drawing voor .NET

In deze gids leer je **hoe je afbeeldingen in batch kunt bijsnijden** naar PNG met Aspose.Drawing, een modern cross‑platform alternatief voor System.Drawing. Als je **afbeeldingen naar PNG wilt bijsnijden** snel, betrouwbaar en op schaal in een .NET‑omgeving, ben je hier op de juiste plek. We lopen de exacte stappen door om een afbeelding te laden, het bijsnijdgebied te definiëren en het resultaat op te slaan als een PNG‑bestand — allemaal met Aspose.Drawing. Je ziet ook hoe je de single‑image‑flow kunt uitbreiden naar een volledige **batch‑bijsnijd**‑pipeline die **meerdere afbeeldingen** in seconden kan **verwerken**.

## Snelle antwoorden
- **Welke bibliotheek moet ik gebruiken?** Aspose.Drawing for .NET (een volledig uitgeruste alternatief voor System.Drawing.Common)  
- **Hoe lang duurt de basis‑bijsnijding?** Meestal minder dan een seconde voor één afbeelding op een moderne CPU  
- **Kan ik bijsnijden naar PNG?** Ja – sla de bijgesneden bitmap op als een PNG‑bestand (zie Stap 6)  
- **Heb ik een licentie nodig?** Een gratis proefversie werkt voor ontwikkeling; een commerciële licentie is vereist voor productie  
- **Is batchverwerking mogelijk?** Absoluut – plaats dezelfde stappen in een lus om meerdere bestanden in seconden te verwerken  

## Hoe afbeeldingen in batch bijsnijden naar PNG?

Laad elk bronbestand met `new Bitmap(path)`, maak een bijpassende lege `Bitmap` voor het bijsnijdgebied, teken de geselecteerde rechthoek met `Graphics.DrawImage`, en roep uiteindelijk `Save("output.png", ImageFormat.Png)` aan. Plaats deze zes regels in een `foreach`‑lus die over een map itereert en je hebt een complete batch‑bijsnijd‑oplossing die tientallen afbeeldingen in seconden verwerkt.

## Waarom Aspose.Drawing gebruiken voor batch‑bijsnijden?

Aspose.Drawing draait op **Windows, Linux en macOS**, verwerkt **500‑plus‑pixel afbeeldingen in minder dan 0,5 seconden** op een typische server‑klasse CPU, en ondersteunt **50+ afbeeldingsformaten** met volledige alfa‑kanaalbehoud. Omdat het native GDI+‑afhankelijkheden elimineert, kun je dezelfde code naar containers, Azure App Service of AWS Lambda implementeren zonder extra bibliotheken, wat het ideaal maakt voor grootschalige afbeeldings‑pipelines. Voor meer ondersteuning, bezoek het [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44).

## Wat is “afbeelding bijsnijden naar PNG”?

De `crop image to PNG`‑operatie haalt een rechthoekig gebied uit een bron‑bitmap en schrijft dat gebied naar een PNG‑bestand. PNG behoudt elk alfacanaal en levert verliesloze compressie, waardoor de resulterende afbeelding ideaal is voor miniaturen, iconen, UI‑assets of elke situatie waarin kwaliteit en transparantie vereist zijn.

## Waarom Aspose.Drawing een alternatief is voor System.Drawing?

Aspose.Drawing fungeert als een drop‑in‑vervanging voor System.Drawing door volledige cross‑platform compatibiliteit te bieden, waardoor native GDI+‑bibliotheken overbodig worden. Het ondersteunt een breed scala aan pixel‑formaten, levert hoge‑prestaties bij beeldbewerking, en bevat geavanceerde functies zoals alfacanaal‑verwerking en uitgebreide formatondersteuning, waardoor het geschikt is voor zowel eenvoudige bewerkingen als grootschalige batchverwerking.

## Vereisten

Voordat we beginnen, zorg ervoor dat je het volgende hebt:

- **Aspose.Drawing‑bibliotheek** geïntegreerd in je .NET‑project. Je kunt deze downloaden van de [Aspose.Drawing downloadpagina](https://releases.aspose.com/drawing/net/).  
- Een map die de bronafbeeldingen bevat die je wilt bijsnijden. Vervang `"Your Document Directory"` in de code‑fragmenten door het daadwerkelijke pad op jouw machine.

## Namespaces importeren

De `System.Drawing`‑namespace geeft ons toegang tot `Bitmap`, `Graphics` en gerelateerde types die Aspose.Drawing uitbreidt.

```csharp
using System.Drawing;
```

## Stapsgewijze handleiding

### Stap 1: maak een bitmap‑canvas

`Bitmap` vertegenwoordigt een afbeelding die in het geheugen is opgeslagen, waardoor pixel‑niveau manipulatie mogelijk is.  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

We beginnen met een leeg canvas met een grootte die het bijgesneden resultaat kan bevatten. Pas de breedte en hoogte aan zodat ze overeenkomen met de afmetingen van het gebied dat je wilt extraheren.

### Stap 2: maak een graphics‑object

`Graphics` biedt een tekenoppervlak voor het renderen van vormen, tekst of andere afbeeldingen op een bitmap.  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

Een `Graphics`‑object stelt ons in staat om op het canvas te tekenen. De `InterpolationMode` bepaalt hoe pixelwaarden worden berekend tijdens schalen of transformaties — `NearestNeighbor` werkt goed voor scherpe randen.

### Stap 3: laad de afbeelding om bij te snijden

`Image` (of `Bitmap`) laadt het bronbestand in het geheugen, klaar voor manipulatie.  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

Laad de bronafbeelding. Zorg ervoor dat het pad naar een bestaand bestand wijst; anders wordt er een uitzondering gegooid.

### Stap 4: definieer bron‑ en doel‑rechthoeken

`Rectangle` definieert een rechthoekig gebied met X-, Y‑, breedte‑ en hoogte‑waarden.  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

De `sourceRectangle` vertelt de API welk deel van de originele afbeelding moet worden behouden. Hier kiezen we het gebied van 50 × 40 pixel links‑boven. Door dezelfde rechthoek toe te wijzen aan `destinationRect`, behouden we het bijgesneden gebied in de oorspronkelijke grootte.

### Stap 5: voer de bijsnijd‑operatie uit

`Graphics.DrawImage` kopieert een deel van de ene afbeelding naar de andere met behulp van de opgegeven bron‑ en doel‑rechthoeken.  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

Dit is de kern **crop image to PNG**‑operatie. De methode respecteert de bron‑rechthoek en schrijft alleen de geselecteerde pixels naar de doel‑bitmap.

### Stap 6: sla de bijgesneden afbeelding op (crop image to PNG)

`Bitmap.Save` schrijft de bitmap in het geheugen naar een bestand met het opgegeven formaat.  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

Tot slot schrijf je het canvas naar schijf als een PNG‑bestand. PNG behoudt elk alfacanaal en biedt verliesloze kwaliteit — ideaal voor UI‑assets.

## Hoe afbeeldingen in batch bijsnijden in een lus?

Itereer over elk bestandspad met `foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))`, herhaal Stappen 1‑6 binnen de lus, en sla elk resultaat op in een doelmap. Dit patroon schaalt lineair, kan worden geparalleliseerd met `Parallel.ForEach` voor nog snellere doorvoer, en verwerkt afbeeldingen efficiënt en snel.

## Veelvoorkomende valkuilen & tips

- **Pixel‑formaat mismatches** – zorg ervoor dat de bronafbeelding en de canvas‑bitmap een compatibel pixel‑formaat delen om kleurverschuivingen te voorkomen.  
- **Afvoer van GDI‑objecten** – wikkel `Bitmap` en `Graphics` in `using`‑statements of roep handmatig `Dispose()` aan; anders kun je onbeheerste bronnen lekken.  
- **Coördinatiefouten** – rechthoekcoördinaten zijn nul‑gebaseerd. Het selecteren van een rechthoek die buiten de grenzen van de bronafbeelding valt, zal een uitzondering veroorzaken.  

## Veelgestelde vragen

**Q: Kan ik afbeeldingen van elk formaat bijsnijden met Aspose.Drawing?**  
A: Ja, Aspose.Drawing ondersteunt een breed scala aan formaten (PNG, JPEG, BMP, GIF, TIFF, enz.), zodat je praktisch elk type afbeelding kunt bijsnijden.

**Q: Zijn er geavanceerde bijsnijdopties beschikbaar?**  
A: Absoluut. Je kunt `GraphicsPath`, `Matrix`‑transformaties combineren, of de `ImageProcessor`‑klasse gebruiken voor complexere selecties zoals cirkelvormige bijsnijdingen.

**Q: Kan ik meerdere bijsnijd‑operaties toepassen op één afbeelding?**  
A: Ja. Na de eerste bijsnijding kun je de resulterende bitmap hergebruiken als nieuwe bron en het proces herhalen om meerdere bijsnijdingen te ketenen.

**Q: Is Aspose.Drawing geschikt voor batch‑afbeeldingsverwerking?**  
A: Zeker. De lichte API en het ontbreken van native afhankelijkheden maken het perfect voor het verwerken van grote afbeeldingscollecties op servers.

**Q: Hoe kan ik ondersteuning krijgen voor vragen over Aspose.Drawing?**  
A: Ga naar het [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44) om hulp te zoeken en contact te maken met de community.

## Gerelateerde tutorials

- [Laad, converteer BMP naar PNG en andere formaten met Aspose.Drawing](/drawing/net/image-editing/load-save/)
- [Hoe Aspose.Drawing licentiëren voor .NET – hoe aspose.drawing licentiëren](/drawing/net/licensing/)
- [Hoe een rechthoek tekenen – coördinatensysteemtransformatie (pagina‑transformatie) met Aspose.Drawing API voor .NET](/drawing/net/coordinate-transformations/page-transformation/)

---

**Laatst bijgewerkt:** 2026-12-12  
**Getest met:** Aspose.Drawing 24.11 for .NET  
**Auteur:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}