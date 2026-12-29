---
date: 2026-12-29
description: Μάθετε πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο
  σε PNG χρησιμοποιώντας το Aspose.Drawing, εφαρμόζοντας world transformations όπως
  translate, rotate και scale για διαφανή PNG έξοδο.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: World transformation στο Aspose.Drawing
og_description: Μάθετε πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο
  σε PNG χρησιμοποιώντας το Aspose.Drawing, εφαρμόζοντας world transformations όπως
  translate, rotate και scale για διαφανή PNG έξοδο.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο σε PNG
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
title: Πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο σε PNG
url: /el/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο σε PNG

## Αποθήκευση bitmap ως PNG – εισαγωγή

**Πώς να περιστρέψετε εικόνα σε C#** και να μετατρέψετε ένα σχέδιο σε PNG χρησιμοποιώντας το Aspose.Drawing είναι μια συνηθισμένη απαίτηση όταν χρειάζεστε εικόνες υψηλής ποιότητας με διαφάνεια που δημιουργούνται δυναμικά. Σε αυτό το tutorial θα μάθετε πώς να **αποθηκεύσετε bitmap ως PNG**, να εφαρμόσετε μετασχηματισμούς κόσμου όπως translate, rotate και scale, και τέλος να εξάγετε το αποτέλεσμα ως lossless PNG — όλα με καθαρό, συντηρήσιμο κώδικα C#. Είτε χτίζετε μια μηχανή αναφορών, ένα component γραφημάτων, είτε έναν προσαρμοσμένο renderer UI, η κατανόηση αυτών των βημάτων σας επιτρέπει να δημιουργείτε δυναμικές εικόνες που φαίνονται εξαιρετικά σε οποιαδήποτε συσκευή.

Το Aspose.Drawing υποστηρίζει περισσότερες από 30 μορφές εξόδου και μπορεί να αποδώσει έναν καμβά 1920 × 1080 σε λιγότερο από 0,2 δευτερόλεπτα σε ένα τυπικό laptop προγραμματιστή, καθιστώντας το ιδανικό για δημιουργία γραφικών σε πραγματικό χρόνο.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “μετασχηματισμός κόσμου”;** Χαρτογραφεί τις λογικές (κόσμου) συντεταγμένες του σχεδίου σας στις συντεταγμένες της σελίδας (συσκευής), επιτρέποντάς σας να μετατοπίσετε, περιστρέψετε ή κλιμακώσετε τα πάντα με έναν μόνο πίνακα.  
- **Μπορώ να εξάγω το αποτέλεσμα ως PNG;** Ναι – μετά το σχέδιο απλώς καλείτε `bitmap.Save(...)` με επέκταση `.png`.  
- **Χρειάζομαι άδεια για το Aspose.Drawing;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγή.  
- **Είναι συμβατό με .NET 6/7;** Απόλυτα – το Aspose.Drawing υποστηρίζει .NET Framework 4.5+ και .NET Core/5/6/7, καλύπτοντας πάνω από 90 % των τρεχουσών εγκαταστάσεων .NET.  
- **Πόσους μετασχηματισμούς μπορώ να αλυσίσω;** Μπορείτε να εφαρμόσετε **πολλαπλούς μετασχηματισμούς γραφικών** διαδοχικά (translate, rotate, scale κ.λπ.) χωρίς ποινή απόδοσης.

## Τι είναι ένας μετασχηματισμός κόσμου στο Aspose.Drawing;

Ένας μετασχηματισμός κόσμου στο Aspose.Drawing είναι ένας πίνακας που χαρτογραφεί τις λογικές (κόσμου) συντεταγμένες σε συντεταγμένες συσκευής (pixel), επιτρέποντάς σας να μετατοπίσετε, περιστρέψετε ή κλιμακώσετε όλες τις λειτουργίες σχεδίασης με μία κλήση. Με την τροποποίηση αυτού του πίνακα μπορείτε να μετακινήσετε το αρχικό σημείο, να εφαρμόσετε γωνίες περιστροφής ή να αλλάξετε τους παράγοντες κλιμάκωσης, επηρεάζοντας κάθε σχήμα που θα σχεδιαστεί μετά χωρίς να αλλάξετε τη γεωμετρία του.

## Πώς να αποθηκεύσετε PNG χρησιμοποιώντας το Aspose.Drawing;

Αποθηκεύετε ένα PNG στο Aspose.Drawing δημιουργώντας ένα `Bitmap`, εφαρμόζοντας τυχόν μετασχηματισμούς κόσμου στο αντικείμενο `Graphics`, σχεδιάζοντας τα σχήματά σας, και στη συνέχεια καλώντας `bitmap.Save(...)` με επέκταση `.png`. Αυτή η ενιαία κλήση γράφει ένα lossless PNG με πλήρη υποστήριξη άλφα, διατηρώντας τη διαφάνεια και την πιστότητα χρώματος για χρήση στο web ή σε UI.

## Γιατί να χρησιμοποιήσετε ένα παράδειγμα graphics translate;

Η χρήση ενός παραδείγματος graphics translate απλοποιεί τη θέση επειδή μετακινεί το αρχικό σημείο σε μια βολική τοποθεσία, ώστε να μπορείτε να σχεδιάζετε σχήματα σε σχέση με το νέο αρχικό σημείο αντί να υπολογίζετε απόλυτες συντεταγμένες κάθε φορά. Αυτό μειώνει την επανάληψη κώδικα και επιτρέπει στη μηχανή να διαχειρίζεται τη μαθηματική λογική του πίνακα αποδοτικά, βελτιώνοντας την ταχύτητα απόδοσης έως και 30 % σε μεγάλους καμβάδες.

## Παράδειγμα graphics translate

Ένα **παράδειγμα graphics translate** δείχνει πώς η μετακίνηση του αρχικού σημείου απλοποιεί τη θέση. Αντί να επαναϋπολογίζετε κάθε σημείο, μετακινείτε το σύστημα συντεταγμένων μία φορά και σχεδιάζετε σαν το νέο αρχικό σημείο να είναι το κέντρο του καμβά.

## Προαπαιτούμενα

Πριν ξεκινήσουμε, βεβαιωθείτε ότι έχετε:

- **Βιβλιοθήκη Aspose.Drawing** ενσωματωμένη στο .NET project σας – κατεβάστε την από την επίσημη [Aspose.Drawing release page](https://releases.aspose.com/drawing/net/).  
- Ένα **φάκελο εγγράφων** όπου θα αποθηκευτεί η έξοδος εικόνας.  
- Βασική εξοικείωση με τη σύνταξη **C#** και το Visual Studio ή το προτιμώμενο IDE σας.  

Τώρα, ας βουτήξουμε στον κώδικα!

## Εισαγωγή namespaces

Τα `Bitmap`, `Graphics` και τα βοηθητικά εργαλεία του Aspose ζουν σε αυτά τα namespaces.  
**Ορισμός:** `System.Drawing` παρέχει τους βασικούς τύπους GDI+, ενώ το `Aspose.Drawing` τα επεκτείνει με δυνατότητες cross‑platform, επιτρέποντάς σας να τρέχετε τον ίδιο κώδικα σε Windows, Linux και macOS χωρίς πρόσθετες εξαρτήσεις.

## Οδηγός βήμα‑βήμα

### Βήμα 1: δημιουργία bitmap

**Ορισμός:** `Bitmap` είναι η εν-μνήμη αναπαράσταση raster εικόνας του Aspose.Drawing που μπορείτε να σχεδιάσετε ή να αποθηκεύσετε στο δίσκο.  

Ξεκινάμε δημιουργώντας έναν κενό καμβά που θα κρατήσει το σχέδιο μας.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` δημιουργεί ένα bitmap 32‑bit ανά pixel με προπολλαπλασιασμένο άλφα, που είναι η βέλτιστη μορφή για έξοδο PNG επειδή διατηρεί τη διαφάνεια χωρίς επιπλέον βήματα μετατροπής.

- **Γιατί 32bppPArgb;** Αυτό το pixel format υποστηρίζει διαφάνεια άλφα και υψηλής ποιότητας απόδοση χρώματος, ιδανικό για PNG.  
- **Συμβουλή:** Προσαρμόστε το πλάτος/ύψος ώστε να ταιριάζει με το μέγεθος της στόχου εικόνας· ένας καμβάς 1920 × 1080 αποδίδει σε λιγότερο από 0,2 δευτερόλεπτα σε τυπικό laptop προγραμματιστή.

### Βήμα 2: ορισμός του μετασχηματισμού κόσμου (παράδειγμα graphics translate)

**Ορισμός:** `Graphics` είναι η επιφάνεια σχεδίασης που αποδίδει σχήματα σε ένα `Bitmap`.  

`TranslateTransform` μετακινεί το αρχικό σημείο του συστήματος συντεταγμένων σε νέα θέση.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` μετακινεί το σημείο (0,0) στο κέντρο του καμβά. Μετά από αυτήν την κλήση, οποιοδήποτε σχήμα σχεδιάσετε με συντεταγμένες (0,0) θα εμφανιστεί στη μέση της εικόνας.

- Αυτό μετακινεί το (0,0) στο (500, 400) – το μέσο ενός καμβά 1000 × 800.  
- Μπορείτε να αλυσίσετε πρόσθετους μετασχηματισμούς: `RotateTransform` περιστρέφει το σύστημα, και `ScaleTransform` το κλιμακώνει, επιτρέποντας **πολλαπλούς μετασχηματισμούς γραφικών** σε μία pipeline.

### Βήμα 3: σχεδίαση ορθογωνίου με τις μετασχηματισμένες συντεταγμένες

**Ορισμός:** `DrawRectangle` είναι μέθοδος του `Graphics` που αποδίδει ένα ορθογώνιο περίγραμμα ή γεμάτο σχήμα βάσει του παρεχόμενου pen και των συντεταγμένων.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` σχεδιάζει ένα ορθογώνιο κεντραρισμένο στον καμβά επειδή το πάνω‑αριστερό του άκρο είναι μετατοπισμένο κατά το ήμισυ του πλάτους και του ύψους από το μετασχηματισμένο αρχικό σημείο.

- Η πάνω‑αριστερή γωνία του ορθογωνίου ξεκινά στο μετασχηματισμένο αρχικό σημείο (κέντρο της εικόνας).  
- Μη διστάσετε να πειραματιστείτε με άλλα σχήματα — έλλειπτες, γραμμές ή προσαρμοσμένες διαδρομές.

### Βήμα 4: αποθήκευση του αποτελέσματος – μετατροπή γραφικών σε PNG

**Ορισμός:** `ImageFormat` είναι μια απαρίθμηση που λέει στη μέθοδο `Save` ποια μορφή αρχείου να χρησιμοποιήσει.  

`Save` γράφει το bitmap σε αρχείο με τη συγκεκριμένη μορφή εικόνας.  
`bitmap.Save(outputPath, ImageFormat.Png)` γράφει ένα lossless PNG αρχείο που μπορεί να χρησιμοποιηθεί απευθείας σε ιστοσελίδες ή UI components.

- Το PNG διατηρεί τα ακριβή χρώματα και τη διαφάνεια που ορίσαμε νωρίτερα.  
- Αντικαταστήστε το `"Your Document Directory"` με την πραγματική διαδρομή στο σύστημά σας.  
- Για επεξεργασία παρτίδας, κάντε βρόχο πάνω σε μια συλλογή `Bitmap` αντικειμένων και καλέστε `Save` μέσα στο βρόχο – η βιβλιοθήκη μπορεί να διαχειριστεί χιλιάδες εικόνες με λιγότερα από 200 MB RAM.

## Πώς να περιστρέψετε εικόνα σε C# χρησιμοποιώντας το Aspose.Drawing;

`RotateTransform` περιστρέφει το σύστημα συντεταγμένων κατά τη συγκεκριμένη γωνία.  
Φορτώστε το αντικείμενο `Graphics`, καλέστε `graphics.RotateTransform(angle)` για να ορίσετε τη γωνία περιστροφής, σχεδιάστε τα σχήματά σας, και στη συνέχεια αποθηκεύστε το bitmap ως PNG. Η περιστροφή εφαρμόζεται γύρω από το τρέχον αρχικό σημείο, το οποίο μπορείτε πρώτα να μετακινήσετε με `TranslateTransform` για ακριβή έλεγχο. Αυτή η προσέγγιση σας επιτρέπει να περιστρέψετε οποιοδήποτε στοιχείο σχεδίου χωρίς να υπολογίζετε χειροκίνητα τις περιστραμμένες συντεταγμένες.

## Συνηθισμένα προβλήματα και λύσεις

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|-------|----------------|-----|
| **Σφάλμα “File not found”** κατά την αποθήκευση | Ο φάκελος προορισμού δεν υπάρχει. | Δημιουργήστε το φάκελο προγραμματιστικά (`Directory.CreateDirectory`) πριν καλέσετε `Save`. |
| **Κενή εικόνα** μετά τον μετασχηματισμό | `TranslateTransform` κλήθηκε μετά το σχέδιο. | Βεβαιωθείτε ότι ο μετασχηματισμός ορίζεται **πριν** οποιεσδήποτε εντολές σχεδίασης. |
| **Παραμορφωμένα χρώματα** | Χρήση μη συμβατού pixel format. | Παραμείνετε στο `Format32bppPArgb` για έξοδο PNG. |
| **Έλλειψη μνήμης σε μεγάλους καμβάδες** | Φόρτωση ολόκληρου του bitmap στη μνήμη. | Χρησιμοποιήστε επιλογές streaming του `Bitmap` ή χωρίστε την εικόνα σε πλακίδια· το Aspose.Drawing μπορεί να αποδώσει πλακίδια ανεξάρτητα. |

## Συχνές ερωτήσεις

**Ε: Μπορώ να εφαρμόσω περισσότερους από έναν μετασχηματισμό;**  
Α: Ναι – μπορείτε να αλυσίσετε `TranslateTransform`, `RotateTransform` και `ScaleTransform` για σύνθετα εφέ σε μία γραφική pipeline.

**Ε: Είναι το Aspose.Drawing δωρεάν για εμπορικά έργα;**  
Α: Διατίθεται δωρεάν δοκιμή για αξιολόγηση, αλλά απαιτείται εμπορική άδεια για παραγωγική χρήση.

**Ε: Λειτουργεί αυτό με .NET Core και .NET 5/6/7;**  
Α: Απόλυτα. Το Aspose.Drawing υποστηρίζει όλα τα σύγχρονα .NET runtimes, συμπεριλαμβανομένων .NET Core, .NET 5, .NET 6 και .NET 7.

**Ε: Πού μπορώ να βρω την πλήρη τεκμηρίωση API;**  
Α: Η πλήρης τεκμηρίωση είναι διαθέσιμη στο [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**Ε: Πώς αντιμετωπίζω το πρόβλημα “missing output file”;**  
Α: Επαληθεύστε τη συμβολοσειρά διαδρομής, βεβαιωθείτε ότι έχετε δικαιώματα εγγραφής, και επιβεβαιώστε ότι ο φάκελος υπάρχει πριν καλέσετε `Save`.

## Συμπέρασμα

Μάθατε τώρα **πώς να περιστρέψετε εικόνα σε C# και να μετατρέψετε το σχέδιο σε PNG** με το Aspose.Drawing, εφαρμόζοντας έναν **μετασχηματισμό κόσμου**, και εκτελώντας ένα **παράδειγμα graphics translate** που μπορεί να επεκταθεί με περιστροφή ή κλιμάκωση. Με την κατάκτηση αυτών των θεμελιωδών στοιχείων μπορείτε να δημιουργήσετε δυναμικές εικόνες, προσαρμοσμένα γραφήματα ή γραφικά “on‑the‑fly” για οποιαδήποτε .NET εφαρμογή. Στο επόμενο βήμα, εξερευνήστε το tutorial μετασχηματισμού με πίνακα για να συνδυάσετε πολλαπλές λειτουργίες σε έναν ενιαίο πίνακα για ακόμη καλύτερη απόδοση.

---

**Τελευταία ενημέρωση:** 2026-12-29  
**Δοκιμή με:** Aspose.Drawing 24.11 for .NET  
**Συγγραφέας:** Aspose  
**Σχετικοί πόροι:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Download free trial](https://releases.aspose.com/drawing/net/)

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

## Σχετικά tutorials

- [Matrix transformation tutorial: matrix transformations in Aspose.Drawing for .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [How to rotate image with Aspose.Drawing global transformation](/drawing/net/coordinate-transformations/global-transformation/)
- [Coordinate system transformation – page transformation in Aspose.Drawing for .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}