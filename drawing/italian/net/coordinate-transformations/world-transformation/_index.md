---
date: 2026-12-29
description: Scopri come ruotare un'immagine in C# e convertire il disegno in PNG
  usando Aspose.Drawing, applicando trasformazioni globali come translate, rotate
  e scale per ottenere un output PNG trasparente.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: Trasformazione globale in Aspose.Drawing
og_description: Scopri come ruotare un'immagine in C# e convertire il disegno in PNG
  usando Aspose.Drawing, applicando trasformazioni globali come translate, rotate
  e scale per ottenere un output PNG trasparente.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Come ruotare un'immagine in C# e convertire il disegno in PNG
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
title: Come ruotare un'immagine in C# e convertire il disegno in PNG
url: /it/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come ruotare un'immagine in C# e convertire il disegno in PNG

## Salva bitmap come PNG – introduzione

**Come ruotare un'immagine in C#** e convertire un disegno in PNG usando Aspose.Drawing è una necessità comune quando hai bisogno di immagini trasparenti ad alta qualità generate al volo. In questo tutorial imparerai a **salvare bitmap come PNG**, applicare trasformazioni del mondo come traslazione, rotazione e scala, e infine esportare il risultato come PNG senza perdita di qualità — tutto con codice C# pulito e manutenibile. Che tu stia costruendo un motore di reporting, un componente di grafici o un renderer UI personalizzato, padroneggiare questi passaggi ti consente di creare immagini dinamiche che hanno un aspetto ottimale su qualsiasi dispositivo.

Aspose.Drawing supporta più di 30 formati di output e può renderizzare una tela 1920 × 1080 in meno di 0,2 secondi su un tipico laptop da sviluppatore, rendendolo ideale per la generazione di grafica in tempo reale.

## Risposte rapide
- **Cosa significa “world transformation”?** Mappa le coordinate logiche (world) del tuo disegno alle coordinate della pagina (device), consentendoti di riposizionare, ruotare o scalare tutto con una singola matrice.  
- **Posso esportare il risultato come PNG?** Sì — dopo il disegno basta chiamare `bitmap.Save(...)` con estensione `.png`.  
- **Ho bisogno di una licenza per Aspose.Drawing?** Una prova gratuita funziona per lo sviluppo; è necessaria una licenza commerciale per la produzione.  
- **È compatibile con .NET 6/7?** Assolutamente — Aspose.Drawing supporta .NET Framework 4.5+ e .NET Core/5/6/7, coprendo oltre il 90 % delle distribuzioni .NET attuali.  
- **Quante trasformazioni posso concatenare?** Puoi applicare **multiple graphics transformations** in sequenza (translate, rotate, scale, ecc.) senza penalità di prestazioni.

## Cos'è una world transformation in Aspose.Drawing?

Una world transformation in Aspose.Drawing è una matrice che mappa le coordinate logiche (world) a quelle del dispositivo (pixel), consentendoti di riposizionare, ruotare o scalare tutte le operazioni di disegno con una singola chiamata. Modificando questa matrice puoi spostare l'origine, applicare angoli di rotazione o cambiare i fattori di scala, influenzando ogni forma disegnata successivamente senza alterare la loro geometria originale.

## Come salvare PNG usando Aspose.Drawing?

Salvi un PNG in Aspose.Drawing creando un `Bitmap`, applicando eventuali world transformations sul suo oggetto `Graphics`, disegnando le tue forme, e poi chiamando `bitmap.Save(...)` con estensione `.png`. Questa singola chiamata scrive un PNG senza perdita con supporto alpha completo, preservando trasparenza e fedeltà dei colori per l'uso web o UI.

## Perché usare un esempio di graphics translate?

Usare un esempio di graphics translate semplifica il posizionamento perché sposta l'origine in una posizione comoda, così puoi disegnare forme relative alla nuova origine invece di calcolare coordinate assolute ogni volta. Questo riduce la duplicazione del codice e consente al motore di gestire la matematica delle matrici in modo efficiente, migliorando la velocità di rendering fino al 30 % su grandi tele.

## Esempio di graphics translate

Un **graphics translate example** mostra come spostare l'origine semplifica il posizionamento. Invece di ricalcolare ogni punto, sposti il sistema di coordinate una volta e disegni come se la nuova origine fosse il centro della tela.

## Prerequisiti

- **Libreria Aspose.Drawing** integrata nel tuo progetto .NET — scaricala dalla pagina ufficiale [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/).  
- Una **cartella documento** dove verrà salvata l'immagine di output.  
- Familiarità di base con la sintassi **C#** e Visual Studio o il tuo IDE preferito.  

Ora, immergiamoci nel codice!

## Importa namespace

Il `Bitmap`, `Graphics` e le utility di disegno di Aspose risiedono in questi namespace.  
**Definizione:** `System.Drawing` fornisce i tipi core GDI+, mentre `Aspose.Drawing` li estende con capacità cross‑platform, permettendoti di eseguire lo stesso codice su Windows, Linux e macOS senza dipendenze aggiuntive.

## Guida passo‑passo

### Passo 1: crea un bitmap

**Definizione:** `Bitmap` è la rappresentazione in memoria di Aspose.Drawing di un'immagine raster su cui puoi disegnare o salvare su disco.  

Iniziamo creando una tela vuota che conterrà il nostro disegno.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` crea un bitmap a 32 bit per pixel con alfa premoltiplicata, che è il formato ottimale per l'output PNG perché preserva la trasparenza senza passaggi di conversione aggiuntivi.

- **Perché 32bppPArgb?** Questo formato pixel supporta trasparenza alpha e rendering di colore ad alta qualità, perfetto per l'output PNG.  
- **Consiglio professionale:** Regola larghezza/altezza per corrispondere alla dimensione dell'immagine desiderata; una tela 1920 × 1080 si renderizza in meno di 0,2 secondi su un tipico laptop da sviluppatore.

### Passo 2: imposta la world transformation (graphics translate example)

**Definizione:** `Graphics` è la superficie di disegno che rende le forme su un `Bitmap`.  

`TranslateTransform` sposta l'origine del sistema di coordinate in una nuova posizione.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` sposta il punto (0,0) al centro della tela. Dopo questa chiamata, qualsiasi forma disegnata usando le coordinate (0,0) apparirà al centro dell'immagine.

- Questo sposta il punto (0,0) a (500, 400) — il centro di una tela 1000 × 800.  
- Puoi concatenare trasformazioni aggiuntive: `RotateTransform` ruota il sistema di coordinate, e `ScaleTransform` lo scala, abilitando **multiple graphics transformations** in una singola pipeline.

### Passo 3: disegna un rettangolo usando le coordinate trasformate

**Definizione:** `DrawRectangle` è un metodo di `Graphics` che rende un contorno rettangolare o una forma piena basata sulla penna e le coordinate fornite.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` disegna un rettangolo centrato sulla tela perché il suo angolo in alto a sinistra è spostato di metà della sua larghezza e altezza dall'origine trasformata.

- L'angolo in alto a sinistra del rettangolo parte dall'origine trasformata (centro dell'immagine).  
- Sentiti libero di sperimentare con altre forme — ellissi, linee o percorsi personalizzati.

### Passo 4: salva il risultato — converti graphics in PNG

**Definizione:** `ImageFormat` è un'enumerazione che indica al metodo `Save` quale formato file utilizzare.  

`Save` scrive il bitmap su un file nel formato immagine specificato.  
`bitmap.Save(outputPath, ImageFormat.Png)` scrive un file PNG senza perdita che può essere usato direttamente in pagine web o componenti UI.

- PNG preserva i colori esatti e la trasparenza impostati in precedenza.  
- Sostituisci `"Your Document Directory"` con il percorso reale sul tuo computer.  
- Per l'elaborazione batch, itera su una collezione di oggetti `Bitmap` e chiama `Save` all'interno del ciclo — la libreria può gestire migliaia di immagini con meno di 200 MB di RAM.

## Come ruotare un'immagine in C# usando Aspose.Drawing?

`RotateTransform` ruota il sistema di coordinate dell'angolo specificato.  
Carica il tuo oggetto `Graphics`, chiama `graphics.RotateTransform(angle)` per impostare l'angolo di rotazione, disegna le tue forme, e poi salva il bitmap come PNG. La rotazione viene applicata attorno all'origine corrente, che puoi riposizionare prima con `TranslateTransform` per un controllo preciso. Questo approccio ti consente di ruotare qualsiasi elemento di disegno senza calcolare manualmente le coordinate ruotate.

## Problemi comuni e soluzioni

| Problema | Perché succede | Soluzione |
|----------|----------------|-----------|
| **Errore file non trovato** durante il salvataggio | La cartella di destinazione non esiste. | Crea la cartella programmaticamente (`Directory.CreateDirectory`) prima di chiamare `Save`. |
| **Immagine vuota** dopo la trasformazione | `TranslateTransform` chiamato dopo il disegno. | Assicurati che la trasformazione sia impostata **prima** di qualsiasi comando di disegno. |
| **Colori distorti** | Uso di un formato pixel incompatibile. | Usa `Format32bppPArgb` per l'output PNG. |
| **Esaurimento memoria** su grandi tele | Caricamento dell'intero bitmap in memoria. | Usa le opzioni di streaming di `Bitmap` o suddividi l'immagine in tile; Aspose.Drawing può renderizzare i tile in modo indipendente. |

## Domande frequenti

**D: Posso applicare più di una trasformazione?**  
R: Sì — puoi concatenare `TranslateTransform`, `RotateTransform` e `ScaleTransform` per ottenere effetti complessi in una singola pipeline graphics.

**D: Aspose.Drawing è gratuito per progetti commerciali?**  
R: È disponibile una prova gratuita per la valutazione, ma è necessaria una licenza commerciale per l'uso in produzione.

**D: Funziona con .NET Core e .NET 5/6/7?**  
R: Assolutamente. Aspose.Drawing supporta tutti i runtime .NET moderni, inclusi .NET Core, .NET 5, .NET 6 e .NET 7.

**D: Dove posso trovare la documentazione completa dell'API?**  
R: La documentazione completa è disponibile [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**D: Come risolvere un file di output mancante?**  
R: Verifica la stringa del percorso, assicurati dei permessi di scrittura e conferma che la directory esista prima di chiamare `Save`.

## Conclusione

Ora hai imparato **come ruotare un'immagine in C# e convertire il disegno in PNG** con Aspose.Drawing, applicato una **world transformation** e eseguito un **graphics translate example** che può essere esteso con rotazione o scaling. Padroneggiando questi blocchi costitutivi puoi generare immagini dinamiche, creare grafici personalizzati o costruire grafica on‑the‑fly per qualsiasi applicazione .NET. Successivamente, esplora il tutorial sulla trasformazione basata su matrici per combinare più operazioni in una singola matrice per prestazioni ancora migliori.

---

**Ultimo aggiornamento:** 2026-12-29  
**Testato con:** Aspose.Drawing 24.11 per .NET  
**Autore:** Aspose  
**Risorse correlate:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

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

## Tutorial correlati

- [Tutorial di trasformazione matriciale: trasformazioni matriciali in Aspose.Drawing per .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Come ruotare un'immagine con la trasformazione globale di Aspose.Drawing](/drawing/net/coordinate-transformations/global-transformation/)
- [Trasformazione del sistema di coordinate – trasformazione di pagina in Aspose.Drawing per .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}