---
date: 2026-12-29
description: Naučte se, jak otočit obdélník pomocí matrix API od Aspose.Drawing v
  .NET. Tento tutoriál ukazuje, jak nakreslit otočený obdélník a použít matrix rotaci,
  translaci a škálování v C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Matrix transformace v Aspose.Drawing
og_description: Naučte se, jak otočit obdélník pomocí Aspose.Drawing matrix API. Průvodce
  zahrnuje kreslení otočených obdélníků, použití matrix rotace, translace a škálování
  v C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Jak otočit obdélník pomocí Aspose.Drawing matrix API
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
title: Jak otočit obdélník pomocí Aspose.Drawing matrix API
url: /cs/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak otočit obdélník pomocí Aspose.Drawing matrix API

## Úvod

V tomto **tutorialu o maticových transformacích** se naučíte **jak otočit obdélník** pomocí třídy `Matrix` z Aspose.Drawing. Ať už vytváříte editor diagramů, generujete automatizované zprávy nebo přidáváte vizuální efekty do server‑side služby, ovládání maticových transformací je nezbytné pro vytváření profesionálně vypadajícího výstupu na Windows, Linuxu i macOS.

## Rychlé odpovědi
- **Co tento tutorial pokrývá?** Ukazuje, jak pomocí matrix API Aspose.Drawing otočit, posunout a změnit měřítko obdélníku.  
- **Potřebuji licenci?** Bezplatná zkušební verze funguje pro vývoj; pro produkční použití je vyžadována komerční licence.  
- **Jaké verze .NET jsou podporovány?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 a novější.  
- **Jak dlouho trvá implementace?** Přibližně 10‑15 minut pro kompletní příklad.  
- **Mohu vidět výstupní obrázek?** Ano – tutorial uloží PNG, který můžete okamžitě otevřít.

## Jak otočit obdélník?

Načtěte bitmapu o rozměrech 500 × 500 pixelů, vytvořte `Matrix`, otočte ji o 15 stupňů a vykreslete obdélník – to je podstata otáčení obdélníku v Aspose.Drawing. Následující kroky vás provedou každým řádkem kódu, takže můžete zkopírovat‑vložit a výsledek okamžitě vidět.

## Co je tutorial o maticových transformacích?

Tutorial o maticových transformacích vysvětluje, jak použít 3 × 3 afinní matici k posunu, otáčení, změně měřítka nebo zkosení grafických primitiv. V Aspose.Drawing třída `Matrix` zapouzdřuje tyto operace a umožňuje libovolnému `GraphicsPath` nebo tvaru být transformován pomocí jediného znovupoužitelného objektu.

## Proč použít Aspose.Drawing pro maticové transformace?

Aspose.Drawing běží na **třech hlavních operačních systémech** (Windows, Linux, macOS) a dokáže vykreslit obrázky až do **10 000 × 10 000 px** za méně než **200 ms** na operaci na typickém serverovém hardware. Knihovna poskytuje **100 % kompatibilitu s GDI+ API**, takže můžete migrovat existující kód System.Drawing bez přepisování logiky a zároveň se vyhnout licenčním omezením, která ovlivňují System.Drawing.Common na ne‑Windows platformách.

## Požadavky

- Funkční vývojové prostředí C# (Visual Studio, Rider nebo VS Code).  
- Aspose.Drawing pro .NET nainstalováno – stáhněte jej z oficiální stránky **[Stránka ke stažení Aspose.Drawing (primární)](https://releases.aspose.com/drawing/net/)** nebo **[Stránka ke stažení Aspose.Drawing (sekundární)](https://releases.aspose.com/drawing/net/)**, pokud jste jej ještě nestáhli.  
- Základní pochopení bitmapových pláten, obdélníků a grafických cest.

## Importovat jmenné prostory

`Bitmap` třída představuje obrázek v paměti, na který můžete kreslit.  
`Graphics` poskytuje kreslicí metody pro tento bitmap.  
`Matrix` definuje afinní transformace aplikované na grafické objekty.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Tyto jmenné prostory vám poskytují přístup k `Bitmap`, `Graphics` a třídě `Matrix` potřebné pro transformace.

## Průvodce krok za krokem

Níže je stručný, číslovaný průchod. Každý krok obsahuje krátké vysvětlení následované přesným kódem, který budete potřebovat (kódové bloky zůstávají nezměněny oproti originálnímu tutorialu).

### Krok 1: nastavit plátno

Vytvořte bitmapu, která bude sloužit jako kreslicí plocha. Také ji vyčistíme neutrálním šedým pozadím, aby transformované tvary vynikly.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Tip:** Použití `Format32bppPArgb` zajišťuje správné zacházení s alfa kanálem, když později použijete anti‑aliasing.

### Krok 2: definovat původní obdélník

Tento obdélník je základní tvar, který budeme transformovat. Jeho souřadnice jsou zvoleny tak, aby byl dobře uvnitř hranic plátna.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Krok 3: otočit obdélník (nakreslit otočený obdélník)

`Matrix` třída je reprezentací 3 × 3 afinní transformační matice v Aspose.Drawing, používané pro otáčení, změnu měřítka a posun. Nyní **aplikujeme rotaci matice** o 15 stupňů kolem počátku. Pomocná metoda `TransformPath` vytvoří `GraphicsPath`, aplikuje zadanou matici a vykreslí transformovaný tvar. Pomocná metoda `TransformPath` (ukázána níže) přijímá lambda výraz, který dostane instanci `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Krok 4: posunout obdélník

Posun přesune tvar, aniž by změnil jeho velikost nebo orientaci. Zde jej posuneme vlevo‑nahoru o 250 pixelů.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Krok 5: změnit měřítko obdélníku (škálování matice C#)

Škálování mění rozměry obdélníku. Faktor `0.3f` sníží jak šířku, tak výšku na 30 % původní velikosti.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Krok 6: uložit výsledek

Nakonec zapíšete transformovaný obrázek na disk. Upravte cestu tak, aby ukazovala na složku, která existuje ve vašem počítači.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Poznámka:** Metoda `TransformPath` (použitá v předchozích krocích) vytvoří `GraphicsPath` z obdélníku, aplikuje poskytnutou matici a vykreslí transformovaný tvar. Je to kompaktní způsob, jak znovu použít stejnou kreslicí logiku pro každou transformaci.

## Jak aplikovat rotaci matice?

Rotaci matice aplikujete voláním `matrix.Rotate(angle, MatrixOrder.Append)`, kde *angle* je úhel ve stupních. Tato metoda vynásobí aktuální transformační matici rotační maticí, čímž otáčí všechny následné kreslicí operace kolem počátku. Pro otočení kolem jiného bodu než je počátek nejprve posuňte tvar k požadovanému pivotu, proveďte rotaci a poté vraťte zpět.

## Časté problémy a řešení

| Problém | Řešení |
|-------|----------|
| **Obrázek je prázdný** | Ujistěte se, že výstupní adresář existuje a máte oprávnění k zápisu. |
| **Transformace vypadají mimo střed** | Pamatujte, že `Matrix.Rotate` otáčí kolem počátku (0,0). Posuňte tvar k požadovanému pivotu před rotací. |
| **Zpoždění výkonu u velkých obrázků** | Používejte `graphics.SmoothingMode = SmoothingMode.AntiAlias;` jen když je potřeba, a rychle uvolňujte objekty `Graphics`. |

## Často kladené otázky

**Otázka: Kde najdu dokumentaci k Aspose.Drawing?**  
**Odpověď:** Dokumentace je dostupná **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Otázka: Jak získám dočasnou licenci pro Aspose.Drawing?**  
**Odpověď:** Získejte dočasnou licenci na **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Otázka: Kde mohu získat podporu nebo se spojit s komunitou?**  
**Odpověď:** Navštivte fórum Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Otázka: Mohu stáhnout Aspose.Drawing pro .NET?**  
**Odpověď:** Ano, stáhněte jej z **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Otázka: Jak mohu zakoupit Aspose.Drawing?**  
**Odpověď:** Zakupte si licenci na **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Závěr

Nyní jste dokončili kompletní **tutorial o maticových transformacích** pomocí Aspose.Drawing pro .NET. Víte, jak **nakreslit otočený obdélník**, **aplikovat rotaci matice** a provést **škálování matice C#** na libovolném tvaru. Experimentujte s řetězením více transformací nebo s použitím vlastních pivotních bodů a odhalte tak ještě kreativnější grafické efekty.

---

**Poslední aktualizace:** 2026-12-29  
**Testováno s:** Aspose.Drawing 24.11 pro .NET  
**Autor:** Aspose  

## Související tutoriály

- [Jak nakreslit obdélník – Transformace souřadnicového systému (Transformace stránky) pomocí Aspose.Drawing API pro .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Jak uložit PNG s Aspose.Drawing – Světová transformace](/drawing/net/coordinate-transformations/world-transformation/)
- [Krok za krokem Transformace – Transformace souřadnic](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}