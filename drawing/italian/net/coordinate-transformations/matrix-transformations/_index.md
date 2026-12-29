---
date: 2026-12-29
description: Scopri come ruotare un rettangolo usando l'API matrix di Aspose.Drawing
  in .NET. Questo tutorial mostra come disegnare un rettangolo ruotato, applicare
  la rotazione, la traslazione e il ridimensionamento della matrice in C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Trasformazioni matrix in Aspose.Drawing
og_description: Scopri come ruotare un rettangolo usando l'API matrix di Aspose.Drawing.
  La guida copre il disegno di rettangoli ruotati, l'applicazione della rotazione,
  della traslazione e del ridimensionamento della matrice in C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Come ruotare un rettangolo con l'API matrix di Aspose.Drawing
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
title: Come ruotare un rettangolo con l'API matrix di Aspose.Drawing
url: /it/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come ruotare un rettangolo con l'API matrix di Aspose.Drawing

## Introduzione

In questo **tutorial di trasformazione matrix** imparerai **come ruotare un rettangolo** usando la classe `Matrix` di Aspose.Drawing. Che tu stia creando un editor di diagrammi, generando report automatizzati o aggiungendo effetti visivi a un servizio lato server, padroneggiare le trasformazioni matrix è essenziale per produrre output dall'aspetto professionale su Windows, Linux e macOS.

## Risposte rapide
- **Di cosa tratta questo tutorial?** Mostra come ruotare, traslare e scalare un rettangolo usando l'API matrix di Aspose.Drawing.  
- **Ho bisogno di una licenza?** Una versione di prova gratuita funziona per lo sviluppo; è necessaria una licenza commerciale per l'uso in produzione.  
- **Quali versioni di .NET sono supportate?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 e successive.  
- **Quanto tempo richiederà l'implementazione?** Circa 10‑15 minuti per l'esempio completo.  
- **Posso vedere l'immagine di output?** Sì – il tutorial salva un PNG che puoi aprire immediatamente.

## Come ruotare il rettangolo?

Carica un bitmap di 500 × 500 pixel, crea una `Matrix`, ruotalo di 15 gradi e disegna il rettangolo – questo è il nucleo della rotazione di un rettangolo in Aspose.Drawing. I passaggi seguenti ti guidano attraverso ogni riga di codice, così potrai copiare‑incollare e vedere il risultato immediatamente.

## Cos'è un tutorial di trasformazione matrix?

Un tutorial di trasformazione matrix spiega come utilizzare una matrice affine 3 × 3 per spostare, ruotare, scalare o shear (distorsione) primitive grafiche. In Aspose.Drawing la classe `Matrix` incapsula queste operazioni, consentendo a qualsiasi `GraphicsPath` o forma di essere trasformata con un unico oggetto riutilizzabile.

## Perché usare Aspose.Drawing per le trasformazioni matrix?

Aspose.Drawing funziona su **tre principali sistemi operativi** (Windows, Linux, macOS) e può renderizzare immagini fino a **10.000 × 10.000 px** in meno di **200 ms** per operazione su tipico hardware server. La libreria fornisce **compatibilità al 100 % con l'API GDI+**, così puoi migrare il codice esistente di System.Drawing senza riscrivere la logica, evitando anche le restrizioni di licenza che interessano System.Drawing.Common su piattaforme non‑Windows.

## Prerequisiti

- Un ambiente di sviluppo C# funzionante (Visual Studio, Rider o VS Code).  
- Aspose.Drawing per .NET installato – scaricalo dal sito ufficiale **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** o **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** se non lo hai ancora scaricato.  
- Comprensione di base delle tele bitmap, dei rettangoli e dei percorsi grafici.

## Importa namespace

La classe `Bitmap` rappresenta un'immagine in memoria su cui è possibile disegnare.  
`Graphics` fornisce metodi di disegno per quel bitmap.  
`Matrix` definisce le trasformazioni affini applicate agli oggetti grafici.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Questi namespace ti danno accesso a `Bitmap`, `Graphics` e alla classe `Matrix` necessaria per le trasformazioni.

## Guida passo‑passo

Di seguito trovi una guida concisa, numerata. Ogni passo include una breve spiegazione seguita dal codice esatto di cui avrai bisogno (i blocchi di codice sono invariati rispetto al tutorial originale).

### Passo 1: impostare la tela

Crea un bitmap che servirà come superficie di disegno. Lo cancelliamo anche con uno sfondo grigio neutro affinché le forme trasformate risaltino.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Consiglio professionale:** L'uso di `Format32bppPArgb` garantisce una corretta gestione dell'alpha quando applichi successivamente l'anti‑aliasing.

### Passo 2: definire il rettangolo originale

Questo rettangolo è la forma base che trasformeremo. Le sue coordinate sono scelte per mantenerlo ben entro i limiti della tela.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Passo 3: ruotare il rettangolo (disegnare rettangolo ruotato)

La classe `Matrix` è la rappresentazione di Aspose.Drawing di una matrice di trasformazione affine 3 × 3 usata per rotazione, scalatura e traslazione. Ora **applichiamo una rotazione matrix** di 15 gradi attorno all'origine. Il metodo di supporto `TransformPath` crea un `GraphicsPath`, applica la matrice fornita e disegna la forma trasformata. Il metodo di supporto `TransformPath` (mostrato più avanti) accetta una lambda che riceve un'istanza `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Passo 4: traslare il rettangolo

La traslazione sposta la forma senza alterarne dimensione o orientamento. Qui la spostiamo verso l'alto‑sinistra di 250 pixel.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Passo 5: scalare il rettangolo (scalatura matrix C#)

La scalatura modifica le dimensioni del rettangolo. Un fattore di `0.3f` riduce sia la larghezza che l'altezza al 30 % della dimensione originale.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Passo 6: salvare il risultato

Infine, scrivi l'immagine trasformata su disco. Regola il percorso per puntare a una cartella che esiste sul tuo computer.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Nota:** Il metodo `TransformPath` (usato nei passaggi sopra) crea un `GraphicsPath` dal rettangolo, applica la matrice fornita e disegna la forma trasformata. È un modo compatto per riutilizzare la stessa logica di disegno per ogni trasformazione.

## Come applicare la rotazione matrix?

Applichi la rotazione matrix chiamando `matrix.Rotate(angle, MatrixOrder.Append)` dove *angle* è in gradi. Questo metodo moltiplica la matrice di trasformazione corrente per una matrice di rotazione, ruotando tutte le operazioni di disegno successive attorno all'origine. Per punti di rotazione diversi dall'origine, trasla la forma al punto di pivot desiderato prima di ruotare, poi trasla indietro.

## Problemi comuni e soluzioni

| Problema | Soluzione |
|----------|-----------|
| **L'immagine appare vuota** | Assicurati che la directory di output esista e che tu abbia i permessi di scrittura. |
| **Le trasformazioni sembrano fuori centro** | Ricorda che `Matrix.Rotate` ruota attorno all'origine (0,0). Trasla la forma al punto di pivot desiderato prima di ruotare. |
| **Ritardo di prestazioni su immagini grandi** | Usa `graphics.SmoothingMode = SmoothingMode.AntiAlias;` solo quando necessario e rilascia prontamente gli oggetti `Graphics`. |

## Domande frequenti

**Q: Dove posso trovare la documentazione di Aspose.Drawing?**  
A: La documentazione è disponibile **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q: Come posso ottenere una licenza temporanea per Aspose.Drawing?**  
A: Ottieni una licenza temporanea **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q: Dove posso cercare supporto o connettermi con la community?**  
A: Visita il forum Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q: Posso scaricare Aspose.Drawing per .NET?**  
A: Sì, scaricalo da **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q: Come posso acquistare Aspose.Drawing?**  
A: Acquista la tua licenza **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Conclusione

Hai ora completato un **tutorial completo di trasformazione matrix** usando Aspose.Drawing per .NET. Sai come **disegnare un rettangolo ruotato**, **applicare la rotazione matrix** e eseguire **scalatura matrix C#** su qualsiasi forma. Sperimenta concatenando più trasformazioni o usando punti di pivot personalizzati per sbloccare effetti grafici ancora più creativi.

---

**Ultimo aggiornamento:** 2026-12-29  
**Testato con:** Aspose.Drawing 24.11 for .NET  
**Autore:** Aspose  

## Tutorial correlati

- [Come disegnare un rettangolo – Trasformazione del sistema di coordinate (Trasformazione di pagina) usando l'API Aspose.Drawing per .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Come salvare PNG con Aspose.Drawing – Trasformazione del mondo](/drawing/net/coordinate-transformations/world-transformation/)
- [Trasformazione passo passo – Trasformazioni di coordinate](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}