---
date: 2026-12-12
description: Naučte se, jak hromadně oříznout obrázky do PNG pomocí API Aspose.Drawing,
  multiplatformní alternativy k System.Drawing pro vývojáře .NET.
images:
- /net/image-editing/cropping/og-image.png
keywords:
- how to batch crop
- crop images to png
- batch image cropping
- crop multiple images
- create image canvas
lastmod: 2026-12-12
linktitle: Návod na ořezávání obrázků – Aspose.Drawing
og_description: Naučte se rychle hromadně oříznout obrázky do PNG pomocí Aspose.Drawing,
  multiplatformní alternativy k System.Drawing pro vývojáře .NET. Postupujte podle
  krok‑za‑krokem instrukcí pro efektivní zpracování více souborů.
og_image_alt: 'Developer guide: batch crop images to PNG using Aspose.Drawing .NET
  API'
og_title: Jak hromadně oříznout obrázky do PNG s Aspose.Drawing pro .NET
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
title: Jak hromadně oříznout obrázky do PNG pomocí Aspose.Drawing pro .NET
url: /cs/net/image-editing/cropping/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak hromadně oříznout obrázky do PNG pomocí Aspose.Drawing pro .NET

V tomto průvodci se naučíte **jak hromadně oříznout** obrázky do PNG pomocí Aspose.Drawing, moderní multiplatformní alternativy k System.Drawing. Pokud potřebujete **oříznout obrázek do PNG** rychle, spolehlivě a ve velkém měřítku v .NET prostředí, jste na správném místě. Provedeme vás přesné kroky načtení obrázku, definování oblasti ořezu a uložení výsledku jako PNG soubor – vše pomocí Aspose.Drawing. Také uvidíte, jak rozšířit tok pro jeden obrázek na kompletní **hromadný ořez** pipeline, která dokáže **zpracovat více obrázků** během několika sekund.

## Rychlé odpovědi
- **Jakou knihovnu mám použít?** Aspose.Drawing pro .NET (plnohodnotná alternativa k System.Drawing.Common)  
- **Jak dlouho trvá základní oříznutí?** Obvykle méně než sekunda pro jeden obrázek na moderním procesoru  
- **Mohu oříznout do PNG?** Ano – uložte oříznutý bitmap jako PNG soubor (viz Krok 6)  
- **Potřebuji licenci?** Bezplatná zkušební verze stačí pro vývoj; pro produkci je vyžadována komerční licence  
- **Je hromadné zpracování možné?** Rozhodně – zabalte stejné kroky do smyčky a zpracujte více souborů během několika sekund  

## Jak hromadně oříznout obrázky do PNG?

Načtěte každý zdrojový soubor pomocí `new Bitmap(path)`, vytvořte odpovídající prázdný `Bitmap` pro oblast ořezu, vykreslete vybraný obdélník pomocí `Graphics.DrawImage` a nakonec zavolejte `Save("output.png", ImageFormat.Png)`. Zabalte těchto šest řádků do `foreach` smyčky, která prochází adresář, a získáte kompletní řešení hromadného ořezu, které během několika sekund zpracuje desítky obrázků.

## Proč použít Aspose.Drawing pro hromadné ořezávání?

Aspose.Drawing běží na **Windows, Linuxu i macOS**, zpracovává **obrázky nad 500 pixelů za méně než 0,5 sekundy** na typickém serverovém procesoru a podporuje **více než 50 formátů** s plnou zachováním alfa kanálu. Díky odstranění nativních závislostí na GDI+ můžete nasadit stejný kód do kontejnerů, Azure App Service nebo AWS Lambda bez dalších knihoven, což jej činí ideálním pro velké image pipeline. Další podporu najdete na [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44).

## Co je „crop image to PNG“?

Operace `crop image to PNG` extrahuje obdélníkovou oblast ze zdrojového bitmapu a zapíše tuto oblast do PNG souboru. PNG zachovává alfa kanál a poskytuje bezztrátovou kompresi, což dělá výsledný obrázek ideální pro náhledy, ikony, UI assety nebo jakoukoli situaci, kde je vyžadována kvalita a průhlednost.

## Proč je Aspose.Drawing alternativou k System.Drawing?

Aspose.Drawing funguje jako drop‑in náhrada za System.Drawing a nabízí plnou multiplatformní kompatibilitu, čímž eliminuje potřebu nativních GDI+ knihoven. Podporuje širokou škálu pixelových formátů, poskytuje vysoce výkonné manipulace s obrázky a zahrnuje pokročilé funkce jako zpracování alfa kanálu a rozsáhlou podporu formátů, což jej činí vhodným jak pro jednoduché úpravy, tak pro velké hromadné zpracování.

## Předpoklady

Než začneme, ujistěte se, že máte:

- **Aspose.Drawing knihovnu** integrovánu do vašeho .NET projektu. Můžete ji stáhnout ze [Aspose.Drawing download page](https://releases.aspose.com/drawing/net/).  
- Složku, která obsahuje zdrojové obrázky, jež chcete oříznout. Nahraďte `"Your Document Directory"` v ukázkovém kódu skutečnou cestou na vašem počítači.

## Importujte jmenné prostory

Jmenný prostor `System.Drawing` nám poskytuje přístup k `Bitmap`, `Graphics` a souvisejícím typům, které Aspose.Drawing rozšiřuje.

```csharp
using System.Drawing;
```

## Průvodce krok za krokem

### Krok 1: vytvořit bitmapové plátno

`Bitmap` představuje obrázek uložený v paměti, umožňující manipulaci na úrovni pixelů.  
```csharp
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
```

Začínáme s prázdným plátnem, jehož velikost odpovídá očekávanému oříznutému výsledku. Upravit šířku a výšku tak, aby odpovídaly rozměrům oblasti, kterou plánujete extrahovat.

### Krok 2: vytvořit grafický objekt

`Graphics` poskytuje kreslicí plochu pro vykreslování tvarů, textu nebo jiných obrázků na bitmapu.  
```csharp
Graphics graphics = Graphics.FromImage(bitmap);
graphics.InterpolationMode = InterpolationMode.NearestNeighbor;
```

Objekt `Graphics` nám umožňuje kreslit na plátno. `InterpolationMode` určuje, jak jsou počítány hodnoty pixelů během škálování nebo transformace – `NearestNeighbor` funguje dobře pro ostré hrany.

### Krok 3: načíst obrázek k oříznutí

`Image` (nebo `Bitmap`) načte zdrojový soubor do paměti, připravený k manipulaci.  
```csharp
Bitmap image = new Bitmap("Your Document Directory" + @"Images\aspose_logo.png");
```

Načtěte zdrojový obrázek. Ujistěte se, že cesta ukazuje na existující soubor; jinak bude vyvolána výjimka.

### Krok 4: definovat zdrojové a cílové obdélníky

`Rectangle` definuje obdélníkovou oblast pomocí hodnot X, Y, šířka a výška.  
```csharp
Rectangle sourceRectangle = new Rectangle(0, 0, 50, 40);
Rectangle destinationRectangle = sourceRectangle;
```

`sourceRectangle` říká API, kterou část původního obrázku si chcete ponechat. Zde vybíráme oblast 50 × 40 pixelů v levém horním rohu. Přiřazením stejného obdélníku k `destinationRect` zachováme oříznutou oblast v její původní velikosti.

### Krok 5: provést operaci oříznutí

`Graphics.DrawImage` kopíruje část jednoho obrázku na druhý pomocí určených zdrojových a cílových obdélníků.  
```csharp
graphics.DrawImage(image, destinationRectangle, sourceRectangle, GraphicsUnit.Pixel);
```

Toto je jádro operace **crop image to PNG**. Metoda respektuje zdrojový obdélník a zapíše pouze vybrané pixely do cílového bitmapu.

### Krok 6: uložit oříznutý obrázek (crop image to PNG)

`Bitmap.Save` zapíše bitmap v paměti do souboru pomocí zvoleného formátu.  
```csharp
bitmap.Save("Your Document Directory" + @"Images\Cropping_out.png");
```

Nakonec zapíšeme plátno na disk jako PNG soubor. PNG zachovává alfa kanál a poskytuje bezztrátovou kvalitu – ideální pro UI assety.

## Jak hromadně oříznout obrázky ve smyčce?

Iterujte přes každou cestu souboru pomocí `foreach (var file in Directory.GetFiles(sourceFolder, "*.*"))`, opakujte Kroky 1‑6 uvnitř smyčky a uložte každý výsledek do cílové složky. Tento vzor škáluje lineárně, může být paralelizován pomocí `Parallel.ForEach` pro ještě rychlejší propustnost a efektivně zpracovává obrázky.

## Časté úskalí a tipy

- **Neshody pixelových formátů** – zajistěte, aby zdrojový obrázek a bitmap plátna měly kompatibilní pixelový formát, aby nedošlo k posunu barev.  
- **Uvolňování GDI objektů** – obalte `Bitmap` a `Graphics` do `using` bloků nebo zavolejte `Dispose()` ručně; jinak můžete uniknout neřízeným prostředkům.  
- **Chyby v souřadnicích** – souřadnice obdélníku jsou nulové. Výběr obdélníku, který přesahuje hranice zdrojového obrázku, vyvolá výjimku.  

## Často kladené otázky

**Q: Mohu oříznout obrázky libovolného formátu pomocí Aspose.Drawing?**  
A: Ano, Aspose.Drawing podporuje širokou škálu formátů (PNG, JPEG, BMP, GIF, TIFF atd.), takže můžete oříznout prakticky jakýkoli typ obrázku.

**Q: Existují pokročilé možnosti ořezávání?**  
A: Rozhodně. Můžete kombinovat `GraphicsPath`, transformace `Matrix` nebo použít třídu `ImageProcessor` pro složitější výběry, jako jsou kruhové ořezy.

**Q: Mohu na jednom obrázku provést více ořezů?**  
A: Ano. Po prvním ořezu můžete použít výsledný bitmap jako nový zdroj a proces opakovat, čímž vytvoříte řetězec více ořezů.

**Q: Je Aspose.Drawing vhodný pro hromadné zpracování obrázků?**  
A: Ano. Jeho lehké API a absence nativních závislostí jej činí perfektním pro zpracování velkých kolekcí obrázků na serverech.

**Q: Jak získám podporu pro dotazy související s Aspose.Drawing?**  
A: Navštivte [Aspose.Drawing Forum](https://forum.aspose.com/c/drawing/44), kde můžete požádat o pomoc a spojit se s komunitou.

## Související tutoriály

- [Načíst, převést BMP na PNG a další formáty pomocí Aspose.Drawing](/drawing/net/image-editing/load-save/)
- [Jak licencovat Aspose.Drawing pro .NET – jak licencovat aspose.drawing](/drawing/net/licensing/)
- [Jak nakreslit obdélník – Transformace souřadnicového systému (transformace stránky) pomocí Aspose.Drawing API pro .NET](/drawing/net/coordinate-transformations/page-transformation/)

---

**Poslední aktualizace:** 2026-12-12  
**Testováno s:** Aspose.Drawing 24.11 pro .NET  
**Autor:** Aspose

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}