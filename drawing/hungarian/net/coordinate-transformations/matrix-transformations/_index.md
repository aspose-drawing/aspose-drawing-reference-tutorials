---
date: 2026-12-29
description: Ismerje meg, hogyan lehet elforgatni egy téglalapot az Aspose.Drawing
  mátrix API használatával .NET környezetben. Ez az útmutató bemutatja a forgatott
  téglalap rajzolását, a mátrix forgatás, transzláció és skálázás alkalmazását C#-ban.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Mátrix transzformációk az Aspose.Drawing-ban
og_description: Ismerje meg, hogyan lehet elforgatni egy téglalapot az Aspose.Drawing
  mátrix API használatával. Az útmutató bemutatja a forgatott téglalapok rajzolását,
  a mátrix forgatás, transzláció és skálázás alkalmazását C#-ban.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Hogyan forgassunk el egy téglalapot az Aspose.Drawing mátrix API-val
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
title: Hogyan forgassunk el egy téglalapot az Aspose.Drawing mátrix API-val
url: /hu/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan forgassunk téglalapot az Aspose.Drawing mátrix API-val

## Bevezetés

Ebben a **mátrix transzformációs útmutatóban** megtanulja, **hogyan forgassunk téglalapot** az Aspose.Drawing `Matrix` osztályával. Akár diagram szerkesztőt épít, automatizált jelentéseket generál, vagy vizuális effektusokat ad egy szerver‑oldali szolgáltatáshoz, a mátrix transzformációk elsajátítása elengedhetetlen a professzionális megjelenésű kimenet előállításához Windows, Linux és macOS rendszereken.

## Gyors válaszok
- **Miről szól ez az útmutató?** Bemutatja, hogyan forgassunk, transzformáljunk és méretezünk egy téglalapot az Aspose.Drawing mátrix API-jával.  
- **Szükségem van licencre?** Egy ingyenes próba verzió fejlesztéshez elegendő; a termeléshez kereskedelmi licenc szükséges.  
- **Mely .NET verziók támogatottak?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 és újabbak.  
- **Mennyi időt vesz igénybe a megvalósítás?** Körülbelül 10‑15 perc a teljes példa elkészítéséhez.  
- **Megtekinthetem a kimeneti képet?** Igen – a tutorial egy PNG‑t ment, amelyet azonnal megnyithat.

## Hogyan forgassunk téglalapot?

Töltsön be egy 500 × 500 pixel méretű bitmapet, hozzon létre egy `Matrix`‑t, forgassa 15 fokkal, majd rajzolja meg a téglalapot – ez a lényeg a téglalap forgatásához az Aspose.Drawing‑ben. Az alábbi lépések sorra veszik a kódsorokat, így egyszerűen másolhatja‑beillesztheti és azonnal láthatja az eredményt.

## Mi az a mátrix transzformációs útmutató?

Egy mátrix transzformációs útmutató elmagyarázza, hogyan használjunk egy 3 × 3-as affín mátrixot grafikai primitívek mozgatására, forgatására, méretezésére vagy nyírására. Az Aspose.Drawing `Matrix` osztálya ezeket a műveleteket kapszulázza, lehetővé téve bármely `GraphicsPath` vagy alakzat átalakítását egyetlen újrahasználható objektummal.

## Miért használjuk az Aspose.Drawing-et mátrix transzformációkhoz?

Az Aspose.Drawing **három fő operációs rendszeren** (Windows, Linux, macOS) fut, és képes **10 000 × 10 000 px** méretű képeket renderelni **200 ms** alatti idő alatt egy tipikus szerver hardveren. A könyvtár **100 % GDI+ API kompatibilitást** biztosít, így a meglévő System.Drawing kódot áttelepítheti újraírás nélkül, miközben elkerüli a System.Drawing.Common‑ra vonatkozó licenckorlátozásokat nem‑Windows platformokon.

## Előfeltételek

- Működő C# fejlesztői környezet (Visual Studio, Rider vagy VS Code).  
- Aspose.Drawing for .NET telepítve – töltse le a hivatalos oldalról **[Aspose.Drawing letöltési oldal (elsődleges)](https://releases.aspose.com/drawing/net/)** vagy **[Aspose.Drawing letöltési oldal (másodlagos)](https://releases.aspose.com/drawing/net/)**, ha még nem tette meg.  
- Alapvető ismeretek bitmap vásznakról, téglalapokról és grafikai útvonalakról.

## Névterek importálása

A `Bitmap` osztály egy memóriában lévő képet képvisel, amelyre rajzolhat.  
A `Graphics` rajzoló metódusokat biztosít ehhez a bitmaphez.  
A `Matrix` definiálja a grafikai objektumokra alkalmazott affín transzformációkat.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Ezek a névterek hozzáférést biztosítanak a `Bitmap`, `Graphics` és a transzformációkhoz szükséges `Matrix` osztályhoz.

## Lépésről‑lépésre útmutató

Az alábbiakban egy tömör, számozott áttekintést talál. Minden lépés rövid magyarázatot tartalmaz, majd a pontos kódot, amelyet a tutorial eredeti kódrészletei tartalmaznak (a kódrészletek változatlanok).

### 1. lépés: a vászon beállítása

Hozzon létre egy bitmapet, amely a rajzolási felületként szolgál. Emellett egy semleges szürke háttérrel törli, hogy a transzformált alakzatok kiemelkedjenek.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Pro tipp:** A `Format32bppPArgb` használata biztosítja a helyes alfa kezelését, amikor később anti‑aliasing‑et alkalmaz.

### 2. lépés: az eredeti téglalap definiálása

Ez a téglalap lesz a kiindulási alakzat, amelyet transzformálunk. Koordinátáit úgy választottuk, hogy jól a vászon határain belül maradjon.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### 3. lépés: a téglalap forgatása (forgatott téglalap rajzolása)

A `Matrix` osztály az Aspose.Drawing 3 × 3-as affín transzformációs mátrixának reprezentációja, amely forgatásra, méretezésre és eltolásra szolgál. Most **mátrix forgatást** alkalmazunk 15 fokban az origó körül. A segédmetódus `TransformPath` létrehoz egy `GraphicsPath`‑t, alkalmazza a megadott mátrixot, és kirajzolja a transzformált alakzatot. A `TransformPath` (később látható) lambda‑t kap, amely egy `Matrix` példányt kap bemenetként.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### 4. lépés: a téglalap eltolása

Az eltolás a alakzatot mozgatja anélkül, hogy méretét vagy orientációját megváltoztatná. Itt bal‑felülre 250 pixelrel toljuk el.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### 5. lépés: a téglalap méretezése (matrix scaling C#)

A méretezés megváltoztatja a téglalap dimenzióit. A `0.3f` faktor a szélességet és magasságot is az eredeti 30 %-ára csökkenti.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### 6. lépés: az eredmény mentése

Végül írja a transzformált képet a lemezre. Állítsa be az elérési utat egy olyan mappára, amely létezik a gépén.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Megjegyzés:** A `TransformPath` metódus (a fenti lépésekben használt) egy `GraphicsPath`‑t hoz létre a téglalapból, alkalmazza a megadott mátrixot, és kirajzolja a transzformált alakzatot. Ez egy kompakt módja annak, hogy ugyanazt a rajzolási logikát újrahasználjuk minden egyes transzformációhoz.

## Hogyan alkalmazzunk mátrix forgatást?

A mátrix forgatást a `matrix.Rotate(angle, MatrixOrder.Append)` hívással alkalmazza, ahol az *angle* fokban van megadva. Ez a metódus a jelenlegi transzformációs mátrixot egy forgatási mátrixszal szorozza, így az összes későbbi rajzolási művelet az origó körül forog. Nem‑origó pivotokhoz előbb transzformálja az alakzatot a kívánt pivot pontba, majd forgassa, végül transzformálja vissza.

## Gyakori problémák és megoldások

| Probléma | Megoldás |
|----------|----------|
| **A kép üresnek jelenik meg** | Győződjön meg róla, hogy a kimeneti könyvtár létezik, és van írási jogosultsága. |
| **A transzformációk elcsúsznak** | Ne feledje, hogy a `Matrix.Rotate` az origó (0,0) körül forgat. Transzformálja az alakzatot a kívánt pivot pontba, mielőtt forgatná. |
| **Teljesítménycsökkenés nagy képeknél** | Használja a `graphics.SmoothingMode = SmoothingMode.AntiAlias;` beállítást csak szükség esetén, és a `Graphics` objektumokat gyorsan dobja el. |

## Gyakran ismételt kérdések

**K: Hol találom az Aspose.Drawing dokumentációját?**  
V: A dokumentáció elérhető **[Aspose.Drawing .NET API referencia](https://reference.aspose.com/drawing/net/)**.

**K: Hogyan szerezhetek ideiglenes licencet az Aspose.Drawing‑hez?**  
V: Szerezze be az ideiglenes licencet a **[ideiglenes licenc oldalról](https://purchase.aspose.com/temporary-license/)**.

**K: Hol kaphatok támogatást vagy csatlakozhatok a közösséghez?**  
V: Látogassa meg az Aspose.Drawing fórumot a **[Aspose.Drawing fórumon](https://forum.aspose.com/c/drawing/44)**.

**K: Letölthetem az Aspose.Drawing‑t .NET‑hez?**  
V: Igen, töltse le a **[Aspose.Drawing letöltési oldalról](https://releases.aspose.com/drawing/net/)**.

**K: Hogyan vásárolhatok Aspose.Drawing licencet?**  
V: Vásárolja meg a licencet a **[Aspose.Drawing vásárlási oldalon](https://purchase.aspose.com/buy)**.

## Következtetés

Most már elvégezte a teljes **mátrix transzformációs útmutatót** az Aspose.Drawing for .NET használatával. Tudja, hogyan **rajzoljon forgatott téglalapot**, **alkalmazzon mátrix forgatást**, és hogyan végezzen **mátrix méretezést C#‑ban** bármely alakzaton. Kísérletezzen több transzformáció láncolásával vagy egyedi pivot pontok használatával, hogy még kreatívabb grafikai hatásokat érjen el.

---

**Utolsó frissítés:** 2026-12-29  
**Tesztelve:** Aspose.Drawing 24.11 for .NET  
**Szerző:** Aspose  

## Kapcsolódó útmutatók

- [Hogyan rajzoljunk téglalapot – Koordináta rendszer transzformáció (Oldal transzformáció) az Aspose.Drawing API-val .NET‑hez](/drawing/net/coordinate-transformations/page-transformation/)
- [Hogyan mentsünk PNG‑t az Aspose.Drawing‑del – Világ transzformáció](/drawing/net/coordinate-transformations/world-transformation/)
- [Lépésről‑lépésre transzformáció – Koordináta transzformációk](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}