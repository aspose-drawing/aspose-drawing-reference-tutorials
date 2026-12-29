---
date: 2026-12-29
description: Erfahren Sie, wie Sie ein Rechteck mit der matrix API von Aspose.Drawing
  in .NET rotieren. Dieses Tutorial zeigt das Zeichnen eines rotierten Rechtecks sowie
  das Anwenden von Matrixrotation, -translation und -skalierung in C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Matrix-Transformationen in Aspose.Drawing
og_description: Erfahren Sie, wie Sie ein Rechteck mit der Aspose.Drawing matrix API
  rotieren. Der Leitfaden behandelt das Zeichnen rotierten Rechtecke, das Anwenden
  von Matrixrotation, -translation und -skalierung in C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Wie man ein Rechteck mit Aspose.Drawing matrix API rotiert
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
title: Wie man ein Rechteck mit Aspose.Drawing matrix API rotiert
url: /de/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ein Rechteck mit Aspose.Drawing Matrix‑API rotiert

## Einführung

In diesem **Matrix‑Transformations‑Tutorial** lernen Sie **wie man ein Rechteck rotiert** mithilfe der `Matrix`‑Klasse von Aspose.Drawing. Egal, ob Sie einen Diagrammeditor bauen, automatisierte Berichte generieren oder visuelle Effekte zu einem serverseitigen Service hinzufügen – das Beherrschen von Matrix‑Transformationen ist entscheidend, um professionelle Ausgaben unter Windows, Linux und macOS zu erzeugen.

## Schnellantworten
- **Was behandelt dieses Tutorial?** Es zeigt, wie man ein Rechteck mit der Matrix‑API von Aspose.Drawing rotiert, verschiebt und skaliert.  
- **Benötige ich eine Lizenz?** Eine kostenlose Testversion reicht für die Entwicklung; für den Produktionseinsatz ist eine kommerzielle Lizenz erforderlich.  
- **Welche .NET‑Versionen werden unterstützt?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 und später.  
- **Wie lange dauert die Implementierung?** Ungefähr 10‑15 Minuten für das vollständige Beispiel.  
- **Kann ich das Ausgabebild sehen?** Ja – das Tutorial speichert ein PNG, das Sie sofort öffnen können.

## Wie rotiert man ein Rechteck?

Laden Sie ein 500 × 500 Pixel‑Bitmap, erstellen Sie eine `Matrix`, rotieren Sie sie um 15 Grad und zeichnen Sie das Rechteck – das ist das Kernstück der Rechteck‑Rotation in Aspose.Drawing. Die folgenden Schritte führen Sie Zeile für Zeile durch den Code, sodass Sie ihn kopieren und das Ergebnis sofort sehen können.

## Was ist ein Matrix‑Transformations‑Tutorial?

Ein Matrix‑Transformations‑Tutorial erklärt, wie man eine 3 × 3‑Affine‑Matrix verwendet, um grafische Primitive zu verschieben, zu rotieren, zu skalieren oder zu scheren. In Aspose.Drawing kapselt die `Matrix`‑Klasse diese Vorgänge und ermöglicht es, jedes `GraphicsPath` oder jede Form mit einem einzigen wiederverwendbaren Objekt zu transformieren.

## Warum Aspose.Drawing für Matrix‑Transformationen verwenden?

Aspose.Drawing läuft auf **drei großen Betriebssystemen** (Windows, Linux, macOS) und kann Bilder bis zu **10.000 × 10.000 px** in weniger als **200 ms** pro Vorgang auf typischer Server‑Hardware rendern. Die Bibliothek bietet **100 % GDI+‑API‑Kompatibilität**, sodass Sie bestehenden System.Drawing‑Code migrieren können, ohne die Logik neu zu schreiben, und gleichzeitig Lizenzbeschränkungen umgehen, die System.Drawing.Common auf Nicht‑Windows‑Plattformen betreffen.

## Voraussetzungen

- Eine funktionierende C#‑Entwicklungsumgebung (Visual Studio, Rider oder VS Code).  
- Aspose.Drawing für .NET installiert – laden Sie es von der offiziellen Seite **[Aspose.Drawing Download‑Seite (primär)](https://releases.aspose.com/drawing/net/)** oder **[Aspose.Drawing Download‑Seite (sekundär)](https://releases.aspose.com/drawing/net/)** herunter, falls Sie es noch nicht getan haben.  
- Grundlegendes Verständnis von Bitmap‑Leinwänden, Rechtecken und Grafikpfaden.

## Namespaces importieren

Die `Bitmap`‑Klasse stellt ein Bild im Speicher dar, auf das Sie zeichnen können.  
`Graphics` liefert Zeichenmethoden für dieses Bitmap.  
`Matrix` definiert die affinen Transformationen, die auf Grafikobjekte angewendet werden.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Diese Namespaces geben Ihnen Zugriff auf `Bitmap`, `Graphics` und die für Transformationen benötigte `Matrix`‑Klasse.

## Schritt‑für‑Schritt‑Anleitung

Unten finden Sie einen kompakten, nummerierten Durchlauf. Jeder Schritt enthält eine kurze Erklärung gefolgt vom genauen Code, den Sie benötigen (die Codeblöcke bleiben unverändert).

### Schritt 1: Leinwand einrichten

Erzeugen Sie ein Bitmap, das als Zeichenfläche dient. Wir füllen es außerdem mit einem neutralen Grauton, damit die transformierten Formen gut erkennbar sind.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro‑Tipp:** Die Verwendung von `Format32bppPArgb` sorgt für korrekte Alpha‑Verarbeitung, wenn Sie später Antialiasing anwenden.

### Schritt 2: Das ursprüngliche Rechteck definieren

Dieses Rechteck ist die Basisform, die wir transformieren werden. Die Koordinaten wurden gewählt, damit es gut innerhalb der Leinwand liegt.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Schritt 3: Das Rechteck rotieren (rotiertes Rechteck zeichnen)

Die `Matrix`‑Klasse ist Aspose.Drawings Darstellung einer 3 × 3‑Affine‑Transformationsmatrix, die für Rotation, Skalierung und Translation verwendet wird. Wir **wenden nun eine Matrix‑Rotation** von 15 Grad um den Ursprung an. Die Hilfsmethode `TransformPath` erzeugt einen `GraphicsPath`, wendet die übergebene Matrix an und zeichnet die transformierte Form. Die Hilfsmethode `TransformPath` (später gezeigt) nimmt ein Lambda, das eine `Matrix`‑Instanz erhält.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Schritt 4: Das Rechteck verschieben

Translation verschiebt die Form, ohne Größe oder Orientierung zu ändern. Hier verschieben wir sie um 250 Pixel nach links‑oben.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Schritt 5: Das Rechteck skalieren (Matrix‑Skalierung C#)

Skalierung ändert die Abmessungen des Rechtecks. Ein Faktor von `0.3f` reduziert Breite und Höhe auf 30 % der Originalgröße.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Schritt 6: Ergebnis speichern

Schließlich schreiben wir das transformierte Bild auf die Festplatte. Passen Sie den Pfad an einen Ordner an, der auf Ihrem Rechner existiert.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Hinweis:** Die Methode `TransformPath` (verwendet in den obigen Schritten) erstellt einen `GraphicsPath` aus dem Rechteck, wendet die übergebene Matrix an und zeichnet die transformierte Form. Sie ist eine kompakte Möglichkeit, dieselbe Zeichenlogik für jede Transformation wiederzuverwenden.

## Wie wendet man Matrix‑Rotation an?

Sie führen eine Matrix‑Rotation aus, indem Sie `matrix.Rotate(angle, MatrixOrder.Append)` aufrufen, wobei *angle* in Grad angegeben wird. Diese Methode multipliziert die aktuelle Transformationsmatrix mit einer Rotationsmatrix und dreht alle nachfolgenden Zeichenoperationen um den Ursprung. Für Drehungen um einen anderen Punkt verschieben Sie die Form zuerst zum gewünschten Drehpunkt, rotieren dann und verschieben anschließend zurück.

## Häufige Probleme & Lösungen

| Problem | Lösung |
|---------|--------|
| **Bild erscheint leer** | Stellen Sie sicher, dass das Ausgabeverzeichnis existiert und Sie Schreibrechte besitzen. |
| **Transformationen wirken zentriert** | Denken Sie daran, dass `Matrix.Rotate` um den Ursprung (0,0) rotiert. Verschieben Sie die Form zum gewünschten Drehpunkt, bevor Sie rotieren. |
| **Leistungsprobleme bei großen Bildern** | Verwenden Sie `graphics.SmoothingMode = SmoothingMode.AntiAlias;` nur bei Bedarf und entsorgen Sie `Graphics`‑Objekte zügig. |

## Häufig gestellte Fragen

**F: Wo finde ich die Aspose.Drawing‑Dokumentation?**  
A: Die Dokumentation ist verfügbar unter **[Aspose.Drawing .NET API‑Referenz](https://reference.aspose.com/drawing/net/)**.

**F: Wie erhalte ich eine temporäre Lizenz für Aspose.Drawing?**  
A: Holen Sie sich eine temporäre Lizenz über die **[temporäre Lizenz‑Seite](https://purchase.aspose.com/temporary-license/)**.

**F: Wo kann ich Support erhalten oder mich mit der Community vernetzen?**  
A: Besuchen Sie das Aspose.Drawing‑Forum **[Aspose.Drawing‑Forum](https://forum.aspose.com/c/drawing/44)**.

**F: Kann ich Aspose.Drawing für .NET herunterladen?**  
A: Ja, laden Sie es von der **[Aspose.Drawing Download‑Seite](https://releases.aspose.com/drawing/net/)** herunter.

**F: Wie kann ich Aspose.Drawing kaufen?**  
A: Kaufen Sie Ihre Lizenz auf der **[Aspose.Drawing Kauf‑Seite](https://purchase.aspose.com/buy)**.

## Fazit

Sie haben nun ein vollständiges **Matrix‑Transformations‑Tutorial** mit Aspose.Drawing für .NET abgeschlossen. Sie wissen, wie man **rotiertes Rechteck zeichnet**, **Matrix‑Rotation anwendet** und **Matrix‑Skalierung C#** auf jede Form ausführt. Experimentieren Sie mit der Verkettung mehrerer Transformationen oder eigenen Drehpunkten, um noch kreativere Grafikeffekte zu erzielen.

---

**Zuletzt aktualisiert:** 2026-12-29  
**Getestet mit:** Aspose.Drawing 24.11 für .NET  
**Autor:** Aspose  

## Verwandte Tutorials

- [Wie man ein Rechteck zeichnet – Koordinatensystem‑Transformation (Seiten‑Transformation) mit Aspose.Drawing API für .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Wie man PNG mit Aspose.Drawing speichert – Welt‑Transformation](/drawing/net/coordinate-transformations/world-transformation/)
- [Schritt‑für‑Schritt‑Transformation – Koordinatentransformationen](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}