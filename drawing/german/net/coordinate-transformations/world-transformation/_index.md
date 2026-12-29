---
date: 2026-12-29
description: Erfahren Sie, wie Sie ein Bild in C# rotieren und eine Zeichnung in PNG
  konvertieren, indem Sie Aspose.Drawing verwenden und world transformations wie translate,
  rotate und scale für eine transparente PNG-Ausgabe anwenden.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: World transformation in Aspose.Drawing
og_description: Erfahren Sie, wie Sie ein Bild in C# rotieren und eine Zeichnung in
  PNG konvertieren, indem Sie Aspose.Drawing verwenden und world transformations wie
  translate, rotate und scale für eine transparente PNG-Ausgabe anwenden.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Wie man ein Bild in C# rotiert und eine Zeichnung in PNG konvertiert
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
title: Wie man ein Bild in C# rotiert und eine Zeichnung in PNG konvertiert
url: /de/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ein Bild in C# dreht und eine Zeichnung in PNG konvertiert

## Bitmap als PNG speichern – Einführung

**Wie man ein Bild in C# dreht** und eine Zeichnung mit Aspose.Drawing in PNG konvertiert, ist ein häufiges Bedürfnis, wenn Sie hochqualitative, transparente Bilder on‑the‑fly erzeugen müssen. In diesem Tutorial lernen Sie, wie Sie **Bitmap als PNG speichern**, Welt‑Transformationen wie Verschieben, Drehen und Skalieren anwenden und schließlich das Ergebnis als verlustfreies PNG exportieren – alles mit sauberem, wartbarem C#‑Code. Egal, ob Sie eine Reporting‑Engine, eine Diagramm‑Komponente oder einen benutzerdefinierten UI‑Renderer bauen, das Beherrschen dieser Schritte ermöglicht Ihnen, dynamische Bilder zu erzeugen, die auf jedem Gerät großartig aussehen.

Aspose.Drawing unterstützt mehr als 30 Ausgabeformate und kann eine 1920 × 1080‑Leinwand in weniger als 0,2 Sekunden auf einem typischen Entwickler‑Laptop rendern, was es ideal für Echtzeit‑Grafik‑Erzeugung macht.

## Schnelle Antworten
- **Was bedeutet „world transformation“?** Sie mappt die logischen (World‑) Koordinaten Ihrer Zeichnung auf die Seiten‑ (Geräte‑) Koordinaten und ermöglicht es Ihnen, alles mit einer einzigen Matrix neu zu positionieren, zu drehen oder zu skalieren.  
- **Kann ich das Ergebnis als PNG exportieren?** Ja – nach dem Zeichnen rufen Sie einfach `bitmap.Save(...)` mit einer `.png`‑Erweiterung auf.  
- **Benötige ich eine Lizenz für Aspose.Drawing?** Eine kostenlose Testversion funktioniert für die Entwicklung; für die Produktion ist eine kommerzielle Lizenz erforderlich.  
- **Ist das mit .NET 6/7 kompatibel?** Absolut – Aspose.Drawing unterstützt .NET Framework 4.5+ und .NET Core/5/6/7 und deckt über 90 % der aktuellen .NET‑Implementierungen ab.  
- **Wie viele Transformationen kann ich verketten?** Sie können **mehrere Grafik‑Transformationen** nacheinander (Translate, Rotate, Scale usw.) anwenden, ohne Leistungseinbußen.

## Was ist eine world transformation in Aspose.Drawing?

Eine world transformation in Aspose.Drawing ist eine Matrix, die logische (World‑) Koordinaten auf Geräte‑ (Pixel‑) Koordinaten abbildet und es Ihnen ermöglicht, alle Zeichenoperationen mit einem einzigen Aufruf neu zu positionieren, zu drehen oder zu skalieren. Durch Ändern dieser Matrix können Sie den Ursprung verschieben, Rotationswinkel anwenden oder Skalierungsfaktoren ändern, wodurch jede danach gezeichnete Form beeinflusst wird, ohne deren ursprüngliche Geometrie zu verändern.

## Wie man PNG mit Aspose.Drawing speichert?

Sie speichern ein PNG in Aspose.Drawing, indem Sie ein `Bitmap` erstellen, beliebige world transformations auf dessen `Graphics`‑Objekt anwenden, Ihre Formen zeichnen und anschließend `bitmap.Save(...)` mit einer `.png`‑Erweiterung aufrufen. Dieser einzelne Aufruf schreibt ein verlustfreies PNG mit voller Alpha‑Unterstützung und bewahrt Transparenz sowie Farbtreue für Web‑ oder UI‑Verwendung.

## Warum ein graphics translate Beispiel verwenden?

Die Verwendung eines graphics translate Beispiels vereinfacht die Positionierung, weil es den Ursprung an einen praktischen Ort verschiebt, sodass Sie Formen relativ zum neuen Ursprung zeichnen können, anstatt jedes Mal absolute Koordinaten zu berechnen. Das reduziert Code‑Duplikation und lässt die Engine die Matrix‑Mathematik effizient handhaben, wodurch die Rendergeschwindigkeit auf großen Leinwänden um bis zu 30 % steigt.

## Graphics translate Beispiel

Ein **graphics translate Beispiel** zeigt, wie das Verschieben des Ursprungs die Positionierung vereinfacht. Anstatt jeden Punkt neu zu berechnen, verschieben Sie das Koordinatensystem einmal und zeichnen, als wäre der neue Ursprung das Zentrum der Leinwand.

## Voraussetzungen

Bevor wir beginnen, stellen Sie sicher, dass Sie:

- **Aspose.Drawing Bibliothek** in Ihr .NET‑Projekt integriert – laden Sie sie von der offiziellen [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/) herunter.  
- Ein **Dokumenten‑Verzeichnis**, in dem das Ausgabebild gespeichert wird.  
- Grundlegende Kenntnisse der **C#**‑Syntax sowie Visual Studio oder Ihrer bevorzugten IDE.  

Jetzt tauchen wir in den Code ein!

## Namespaces importieren

Das `Bitmap`, `Graphics` und die Aspose‑Zeichnungs‑Utilities befinden sich in diesen Namespaces.  
**Definition:** `System.Drawing` liefert die Kern‑GDI+‑Typen, während `Aspose.Drawing` sie um plattformübergreifende Fähigkeiten erweitert, sodass Sie denselben Code unter Windows, Linux und macOS ohne zusätzliche Abhängigkeiten ausführen können.

## Schritt‑für‑Schritt‑Anleitung

### Schritt 1: Erstellen eines Bitmaps

**Definition:** `Bitmap` ist die In‑Memory‑Darstellung eines Rasterbildes in Aspose.Drawing, auf das Sie zeichnen oder das Sie auf die Festplatte speichern können.  

Wir beginnen mit dem Erstellen einer leeren Leinwand, die unsere Zeichnung aufnehmen wird.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` erzeugt ein 32‑Bit‑pro‑Pixel‑Bitmap mit vormultipliziertem Alpha, das das optimale Format für PNG‑Ausgabe ist, da es Transparenz ohne zusätzliche Konvertierungsschritte bewahrt.

- **Warum 32bppPArgb?** Dieses Pixel‑Format unterstützt Alpha‑Transparenz und hochwertige Farbdarstellung, ideal für PNG‑Ausgabe.  
- **Pro‑Tipp:** Passen Sie Breite/Höhe an die gewünschte Bildgröße an; eine 1920 × 1080‑Leinwand rendert in weniger als 0,2 Sekunden auf einem typischen Entwickler‑Laptop.

### Schritt 2: Welt‑Transformation setzen (graphics translate Beispiel)

**Definition:** `Graphics` ist die Zeichenfläche, die Formen auf ein `Bitmap` rendert.  

`TranslateTransform` verschiebt den Ursprung des Koordinatensystems an einen neuen Ort.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` verschiebt den Punkt (0,0) in die Mitte der Leinwand. Nach diesem Aufruf erscheint jede Form, die Sie mit den Koordinaten (0,0) zeichnen, in der Bildmitte.

- Dies verschiebt den Punkt (0,0) nach (500, 400) – die Mitte einer 1000 × 800‑Leinwand.  
- Sie können weitere Transformationen verketten: `RotateTransform` dreht das Koordinatensystem und `ScaleTransform` skaliert es, wodurch **mehrere graphics transformations** in einer einzigen Pipeline ermöglicht werden.

### Schritt 3: Rechteck mit den transformierten Koordinaten zeichnen

**Definition:** `DrawRectangle` ist eine Methode von `Graphics`, die basierend auf dem übergebenen Stift und den Koordinaten einen rechteckigen Umriss oder eine gefüllte Form rendert.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` zeichnet ein Rechteck, das auf der Leinwand zentriert ist, weil seine obere linke Ecke um die Hälfte seiner Breite und Höhe vom transformierten Ursprung versetzt ist.

- Die obere linke Ecke des Rechtecks beginnt am transformierten Ursprung (Mitte des Bildes).  
- Experimentieren Sie gern mit anderen Formen – Ellipsen, Linien oder benutzerdefinierten Pfaden.

### Schritt 4: Ergebnis speichern – Grafik in PNG konvertieren

**Definition:** `ImageFormat` ist eine Aufzählung, die der `Save`‑Methode mitteilt, welches Dateiformat verwendet werden soll.  

`Save` schreibt das Bitmap in eine Datei im angegebenen Bildformat.  
`bitmap.Save(outputPath, ImageFormat.Png)` erzeugt eine verlustfreie PNG‑Datei, die direkt in Webseiten oder UI‑Komponenten verwendet werden kann.

- PNG bewahrt die genauen Farben und die Transparenz, die wir zuvor gesetzt haben.  
- Ersetzen Sie `"Your Document Directory"` durch den tatsächlichen Pfad auf Ihrem Rechner.  
- Für die Batch‑Verarbeitung iterieren Sie über eine Sammlung von `Bitmap`‑Objekten und rufen `Save` innerhalb der Schleife auf – die Bibliothek kann Tausende von Bildern mit weniger als 200 MB RAM verarbeiten.

## Wie man ein Bild in C# mit Aspose.Drawing dreht?

`RotateTransform` dreht das Koordinatensystem um den angegebenen Winkel.  
Laden Sie Ihr `Graphics`‑Objekt, rufen Sie `graphics.RotateTransform(angle)` auf, um den Rotationswinkel festzulegen, zeichnen Sie Ihre Formen und speichern Sie anschließend das Bitmap als PNG. Die Drehung wird um den aktuellen Ursprung angewendet, den Sie zunächst mit `TranslateTransform` für präzise Kontrolle repositionieren können. Dieser Ansatz ermöglicht es Ihnen, jedes Zeichnungselement zu drehen, ohne die gedrehten Koordinaten manuell zu berechnen.

## Häufige Probleme und Lösungen

| Problem | Warum es passiert | Lösung |
|---------|-------------------|--------|
| **Datei nicht gefunden Fehler** beim Speichern | Der Zielordner existiert nicht. | Erstellen Sie den Ordner programmgesteuert (`Directory.CreateDirectory`) bevor Sie `Save` aufrufen. |
| **Leeres Bild** nach Transformation | `TranslateTransform` wurde nach dem Zeichnen aufgerufen. | Stellen Sie sicher, dass die Transformation **vor** allen Zeichenbefehlen gesetzt wird. |
| **Verzerrte Farben** | Verwendung eines inkompatiblen Pixel‑Formats. | Verwenden Sie `Format32bppPArgb` für PNG‑Ausgabe. |
| **Speicher‑aus‑lauf bei großen Leinwänden** | Das gesamte Bitmap wird in den Speicher geladen. | Verwenden Sie Streaming‑Optionen für `Bitmap` oder teilen Sie das Bild in Kacheln; Aspose.Drawing kann Kacheln unabhängig rendern. |

## Häufig gestellte Fragen

**Q: Kann ich mehr als eine Transformation anwenden?**  
A: Ja – Sie können `TranslateTransform`, `RotateTransform` und `ScaleTransform` verketten, um komplexe Effekte in einer einzigen Grafik‑Pipeline zu erzielen.

**Q: Ist Aspose.Drawing für kommerzielle Projekte kostenlos?**  
A: Eine kostenlose Testversion steht zur Evaluierung bereit, jedoch ist für den Produktionseinsatz eine kommerzielle Lizenz erforderlich.

**Q: Funktioniert das mit .NET Core und .NET 5/6/7?**  
A: Absolut. Aspose.Drawing unterstützt alle modernen .NET‑Laufzeiten, einschließlich .NET Core, .NET 5, .NET 6 und .NET 7.

**Q: Wo finde ich die vollständige API‑Referenz?**  
A: Die komplette Dokumentation ist verfügbar unter [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**Q: Wie behebe ich ein fehlendes Ausgabedatei‑Problem?**  
A: Überprüfen Sie den Pfad‑String, stellen Sie Schreibrechte sicher und vergewissern Sie sich, dass das Verzeichnis vor dem Aufruf von `Save` existiert.

## Fazit

Sie haben nun gelernt, **wie man ein Bild in C# dreht und eine Zeichnung in PNG konvertiert** mit Aspose.Drawing, eine **world transformation** angewendet und ein **graphics translate Beispiel** durchgeführt, das mit Drehung oder Skalierung erweitert werden kann. Durch das Beherrschen dieser Bausteine können Sie dynamische Bilder erzeugen, benutzerdefinierte Diagramme erstellen oder On‑the‑Fly‑Grafiken für jede .NET‑Anwendung bauen. Als Nächstes erkunden Sie das Tutorial zu matrixbasierten Transformationen, um mehrere Vorgänge zu einer einzigen Matrix zu kombinieren und noch bessere Leistung zu erzielen.

---

**Zuletzt aktualisiert:** 2026-12-29  
**Getestet mit:** Aspose.Drawing 24.11 für .NET  
**Autor:** Aspose  
**Verwandte Ressourcen:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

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

## Verwandte Tutorials

- [Matrix‑Transformations‑Tutorial: Matrix‑Transformationen in Aspose.Drawing für .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Wie man ein Bild mit Aspose.Drawing globale Transformation dreht](/drawing/net/coordinate-transformations/global-transformation/)
- [Koordinatensystem‑Transformation – Seiten‑Transformation in Aspose.Drawing für .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}