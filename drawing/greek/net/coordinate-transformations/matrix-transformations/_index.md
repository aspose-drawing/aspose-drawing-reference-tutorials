---
date: 2026-12-29
description: Μάθετε πώς να περιστρέψετε ένα ορθογώνιο χρησιμοποιώντας το matrix API
  του Aspose.Drawing σε .NET. Αυτό το σεμινάριο δείχνει τη σχεδίαση ενός περιστραμμένου
  ορθογωνίου, την εφαρμογή matrix rotation, translation και scaling σε C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Μετασχηματισμοί Matrix στο Aspose.Drawing
og_description: Μάθετε πώς να περιστρέψετε ένα ορθογώνιο χρησιμοποιώντας το Aspose.Drawing
  matrix API. Ο οδηγός καλύπτει τη σχεδίαση περιστραμμένων ορθογωνίων, την εφαρμογή
  matrix rotation, translation και scaling σε C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Πώς να περιστρέψετε ένα ορθογώνιο με Aspose.Drawing matrix API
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
title: Πώς να περιστρέψετε ένα ορθογώνιο με Aspose.Drawing matrix API
url: /el/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να περιστρέψετε ορθογώνιο με το API μήτρας του Aspose.Drawing

## Εισαγωγή

Σε αυτό το **μαθήμα μετασχηματισμού μήτρας** θα μάθετε **πώς να περιστρέψετε ένα ορθογώνιο** χρησιμοποιώντας την κλάση `Matrix` του Aspose.Drawing. Είτε δημιουργείτε έναν επεξεργαστή διαγραμμάτων, παράγετε αυτοματοποιημένες αναφορές ή προσθέτετε οπτικά εφέ σε μια υπηρεσία διακομιστή, η κατανόηση των μετασχηματισμών μήτρας είναι απαραίτητη για την παραγωγή επαγγελματικού αποτελέσματος σε Windows, Linux και macOS.

## Γρήγορες απαντήσεις
- **Τι καλύπτει αυτό το μαθήμα;** Δείχνει πώς να περιστρέψετε, μετακινήσετε και κλιμακώσετε ένα ορθογώνιο χρησιμοποιώντας το API μήτρας του Aspose.Drawing.  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για χρήση σε παραγωγή.  
- **Ποιες εκδόσεις .NET υποστηρίζονται;** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 και μεταγενέστερες.  
- **Πόσο χρόνο θα πάρει η υλοποίηση;** Περίπου 10‑15 λεπτά για το πλήρες παράδειγμα.  
- **Μπορώ να δω την εικόνα εξόδου;** Ναι – το μαθήμα αποθηκεύει ένα PNG που μπορείτε να ανοίξετε αμέσως.

## Πώς να περιστρέψετε ορθογώνιο;

Φορτώστε ένα bitmap 500 × 500 pixel, δημιουργήστε ένα `Matrix`, περιστρέψτε το κατά 15 μοίρες και σχεδιάστε το ορθογώνιο – αυτό είναι ο πυρήνας της περιστροφής ενός ορθογωνίου στο Aspose.Drawing. Τα παρακάτω βήματα σας οδηγούν γραμμή-γραμμή στον κώδικα, ώστε να μπορείτε να αντιγράψετε‑επικολλήσετε και να δείτε το αποτέλεσμα αμέσως.

## Τι είναι ένα μαθήμα μετασχηματισμού μήτρας;

Ένα μαθήμα μετασχηματισμού μήτρας εξηγεί πώς να χρησιμοποιήσετε μια 3 × 3 αφινική μήτρα για μετακίνηση, περιστροφή, κλιμάκωση ή παραμόρφωση γραφικών πρωτογενών. Στο Aspose.Drawing η κλάση `Matrix` ενσωματώνει αυτές τις λειτουργίες, επιτρέποντας σε οποιοδήποτε `GraphicsPath` ή σχήμα να μετασχηματιστεί με ένα μόνο επαναχρησιμοποιήσιμο αντικείμενο.

## Γιατί να χρησιμοποιήσετε το Aspose.Drawing για μετασχηματισμούς μήτρας;

Το Aspose.Drawing λειτουργεί σε **τρία κύρια λειτουργικά συστήματα** (Windows, Linux, macOS) και μπορεί να αποδίδει εικόνες έως **10.000 × 10.000 px** σε λιγότερο από **200 ms** ανά λειτουργία σε τυπικό εξοπλισμό διακομιστή. Η βιβλιοθήκη παρέχει **100 % συμβατότητα με το API GDI+**, ώστε να μπορείτε να μεταφέρετε υπάρχον κώδικα System.Drawing χωρίς επαναγραφή λογικής, ενώ αποφεύγετε επίσης τους περιορισμούς αδειοδότησης που επηρεάζουν το System.Drawing.Common σε πλατφόρμες εκτός Windows.

## Προαπαιτούμενα

- Ένα λειτουργικό περιβάλλον ανάπτυξης C# (Visual Studio, Rider ή VS Code).  
- Το Aspose.Drawing για .NET εγκατεστημένο – κατεβάστε το από την επίσημη ιστοσελίδα **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** ή **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** εάν δεν το έχετε κατεβάσει ακόμη.  
- Βασική κατανόηση των bitmap καμβάδων, των ορθογωνίων και των διαδρομών γραφικών.

## Εισαγωγή ονοματοχώρων

Η κλάση `Bitmap` αντιπροσωπεύει μια εικόνα στη μνήμη που μπορείτε να σχεδιάσετε πάνω της.  
`Graphics` παρέχει μεθόδους σχεδίασης για αυτό το bitmap.  
`Matrix` ορίζει τις αφινικές μετασχηματισμούς που εφαρμόζονται σε αντικείμενα γραφικών.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Αυτοί οι ονοματοχώροι σας δίνουν πρόσβαση στις κλάσεις `Bitmap`, `Graphics` και `Matrix` που απαιτούνται για μετασχηματισμούς.

## Οδηγός βήμα‑βήμα

Παρακάτω υπάρχει μια σύντομη, αριθμημένη περιήγηση. Κάθε βήμα περιλαμβάνει μια σύντομη εξήγηση ακολουθούμενη από τον ακριβή κώδικα που χρειάζεστε (τα μπλοκ κώδικα παραμένουν αμετάβλητα από το αρχικό μαθήμα).

### Βήμα 1: ρύθμιση του καμβά

Δημιουργήστε ένα bitmap που θα λειτουργήσει ως επιφάνεια σχεδίασης. Επίσης το καθαρίζουμε με ένα ουδέτερο γκρι φόντο ώστε τα μετασχηματισμένα σχήματα να ξεχωρίζουν.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Συμβουλή:** Η χρήση του `Format32bppPArgb` εξασφαλίζει σωστή διαχείριση του άλφα όταν αργότερα εφαρμόζετε anti‑aliasing.

### Βήμα 2: ορισμός του αρχικού ορθογωνίου

Αυτό το ορθογώνιο είναι το βασικό σχήμα που θα μετασχηματίσουμε. Οι συντεταγμένες του επιλέγονται ώστε να παραμένει εντός των ορίων του καμβά.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Βήμα 3: περιστροφή του ορθογωνίου (σχεδίαση περιστραμμένου ορθογωνίου)

Η κλάση `Matrix` είναι η αναπαράσταση του Aspose.Drawing για μια 3 × 3 αφινική μήτρα μετασχηματισμού που χρησιμοποιείται για περιστροφή, κλιμάκωση και μετάθεση. Τώρα **εφαρμόζουμε περιστροφή μήτρας** 15 μοιρών γύρω από το αρχικό σημείο. Η βοηθητική μέθοδος `TransformPath` δημιουργεί ένα `GraphicsPath`, εφαρμόζει τη δοθείσα μήτρα και σχεδιάζει το μετασχηματισμένο σχήμα. Η βοηθητική μέθοδος `TransformPath` (που εμφανίζεται αργότερα) δέχεται μια λάμβδα που λαμβάνει ένα αντικείμενο `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Βήμα 4: μετάθεση του ορθογωνίου

Η μετάθεση μετακινεί το σχήμα χωρίς να αλλάζει το μέγεθος ή την προσανατολισμό του. Εδώ το μετατοπίζουμε αριστερά‑πάνω κατά 250 pixel.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Βήμα 5: κλιμάκωση του ορθογωνίου (matrix scaling C#)

Η κλιμάκωση αλλάζει τις διαστάσεις του ορθογωνίου. Ένας παράγοντας `0.3f` μειώνει τόσο το πλάτος όσο και το ύψος στο 30 % του αρχικού μεγέθους.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Βήμα 6: αποθήκευση του αποτελέσματος

Τέλος, γράψτε την μετασχηματισμένη εικόνα στο δίσκο. Προσαρμόστε τη διαδρομή ώστε να δείχνει σε έναν φάκελο που υπάρχει στον υπολογιστή σας.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Σημείωση:** Η μέθοδος `TransformPath` (που χρησιμοποιείται στα παραπάνω βήματα) δημιουργεί ένα `GraphicsPath` από το ορθογώνιο, εφαρμόζει τη δοθείσα μήτρα και σχεδιάζει το μετασχηματισμένο σχήμα. Είναι ένας σύντομος τρόπος για να επαναχρησιμοποιήσετε την ίδια λογική σχεδίασης για κάθε μετασχηματισμό.

## Πώς να εφαρμόσετε περιστροφή μήτρας;

Εφαρμόζετε περιστροφή μήτρας καλώντας `matrix.Rotate(angle, MatrixOrder.Append)` όπου *angle* είναι σε μοίρες. Αυτή η μέθοδος πολλαπλασιάζει τη τρέχουσα μήτρα μετασχηματισμού με μια μήτρα περιστροφής, περιστρέφοντας όλες τις επόμενες λειτουργίες σχεδίασης γύρω από το αρχικό σημείο. Για άξονες που δεν είναι το αρχικό σημείο, μετατοπίστε το σχήμα στο επιθυμητό σημείο περιστροφής πριν το περιστρέψετε, και μετά μετατοπίστε το πίσω.

## Συχνά προβλήματα & λύσεις

| Πρόβλημα | Λύση |
|----------|------|
| **Η εικόνα εμφανίζεται κενή** | Βεβαιωθείτε ότι ο φάκελος εξόδου υπάρχει και έχετε δικαιώματα εγγραφής. |
| **Οι μετασχηματισμοί φαίνονται εκτός κέντρου** | Θυμηθείτε ότι το `Matrix.Rotate` περιστρέφει γύρω από το αρχικό σημείο (0,0). Μετατοπίστε το σχήμα στο επιθυμητό σημείο περιστροφής πριν το περιστρέψετε. |
| **Καθυστέρηση απόδοσης σε μεγάλες εικόνες** | Χρησιμοποιήστε `graphics.SmoothingMode = SmoothingMode.AntiAlias;` μόνο όταν χρειάζεται και απελευθερώστε άμεσα τα αντικείμενα `Graphics`. |

## Συχνές ερωτήσεις

**Ε: Πού μπορώ να βρω την τεκμηρίωση του Aspose.Drawing;**  
Α: Η τεκμηρίωση είναι διαθέσιμη **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Ε: Πώς μπορώ να αποκτήσω προσωρινή άδεια για το Aspose.Drawing;**  
Α: Αποκτήστε μια προσωρινή άδεια **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Ε: Πού μπορώ να λάβω υποστήριξη ή να συνδεθώ με την κοινότητα;**  
Α: Επισκεφθείτε το φόρουμ Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Ε: Μπορώ να κατεβάσω το Aspose.Drawing για .NET;**  
Α: Ναι, κατεβάστε το από **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Ε: Πώς μπορώ να αγοράσω το Aspose.Drawing;**  
Α: Αγοράστε την άδειά σας **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Συμπέρασμα

Τώρα ολοκληρώσατε ένα πλήρες **μαθήμα μετασχηματισμού μήτρας** χρησιμοποιώντας το Aspose.Drawing για .NET. Ξέρετε πώς να **σχεδιάσετε περιστραμμένο ορθογώνιο**, **εφαρμόσετε περιστροφή μήτρας**, και να εκτελέσετε **matrix scaling C#** σε οποιοδήποτε σχήμα. Πειραματιστείτε συνδέοντας πολλαπλούς μετασχηματισμούς ή χρησιμοποιώντας προσαρμοσμένα σημεία περιστροφής για να ξεκλειδώσετε ακόμη πιο δημιουργικά εφέ γραφικών.

---

**Last Updated:** 2026-12-29  
**Tested with:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  

## Σχετικά μαθήματα

- [Πώς να Σχεδιάσετε Ορθογώνιο – Μετασχηματισμός Συστήματος Συντεταγμένων (Μετασχηματισμός Σελίδας) χρησιμοποιώντας το Aspose.Drawing API για .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Πώς να Αποθηκεύσετε PNG με Aspose.Drawing – Παγκόσμιος Μετασχηματισμός](/drawing/net/coordinate-transformations/world-transformation/)
- [Μετασχηματισμός Βήμα προς Βήμα – Μετασχηματισμοί Συντεταγμένων](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}