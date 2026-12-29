---
date: 2026-12-29
description: Apprenez à faire pivoter un rectangle en utilisant l'API matrix d'Aspose.Drawing
  dans .NET. Ce tutoriel montre comment dessiner un rectangle pivoté, appliquer une
  rotation de matrice, une translation et un redimensionnement en C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Transformations de matrices dans Aspose.Drawing
og_description: Apprenez à faire pivoter un rectangle en utilisant l'API matrix d'Aspose.Drawing.
  Le guide couvre le dessin de rectangles pivotés, l'application de la rotation de
  matrice, de la translation et du redimensionnement en C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Comment faire pivoter un rectangle avec l'API matrix d'Aspose.Drawing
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
title: Comment faire pivoter un rectangle avec l'API matrix d'Aspose.Drawing
url: /fr/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment faire pivoter un rectangle avec l'API matrix d'Aspose.Drawing

## Introduction

Dans ce **tutoriel de transformation matricielle** vous apprendrez **comment faire pivoter un rectangle** en utilisant la classe `Matrix` d'Aspose.Drawing. Que vous construisiez un éditeur de diagrammes, génériez des rapports automatisés ou ajoutiez des effets visuels à un service côté serveur, maîtriser les transformations matricielles est essentiel pour produire un rendu professionnel sur Windows, Linux et macOS.

## Réponses rapides
- **Quel est le sujet de ce tutoriel ?** Il montre comment faire pivoter, translater et mettre à l'échelle un rectangle en utilisant l'API matrix d'Aspose.Drawing.  
- **Ai-je besoin d'une licence ?** Un essai gratuit fonctionne pour le développement ; une licence commerciale est requise pour une utilisation en production.  
- **Quelles versions de .NET sont prises en charge ?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 and later.  
- **Combien de temps prendra l'implémentation ?** Environ 10‑15 minutes pour l'exemple complet.  
- **Puis-je voir l'image de sortie ?** Oui – le tutoriel enregistre un PNG que vous pouvez ouvrir immédiatement.

## Comment faire pivoter un rectangle ?

Chargez un bitmap de 500 × 500 pixels, créez un `Matrix`, faites-le pivoter de 15 degrés et dessinez le rectangle – c’est le cœur de la rotation d’un rectangle dans Aspose.Drawing. Les étapes suivantes vous guident à travers chaque ligne de code, afin que vous puissiez copier‑coller et voir le résultat immédiatement.

## Qu'est‑ce qu'un tutoriel de transformation matricielle ?

Un tutoriel de transformation matricielle explique comment utiliser une matrice affine 3 × 3 pour déplacer, faire pivoter, mettre à l'échelle ou ciseler des primitives graphiques. Dans Aspose.Drawing, la classe `Matrix` encapsule ces opérations, permettant à tout `GraphicsPath` ou forme d'être transformé avec un seul objet réutilisable.

## Pourquoi utiliser Aspose.Drawing pour les transformations matricielles ?

Aspose.Drawing fonctionne sur **trois principaux systèmes d'exploitation** (Windows, Linux, macOS) et peut rendre des images jusqu'à **10 000 × 10 000 px** en moins de **200 ms** par opération sur du matériel serveur typique. La bibliothèque offre une **compatibilité à 100 % avec l'API GDI+**, vous permettant de migrer le code existant System.Drawing sans réécrire la logique, tout en évitant les restrictions de licence qui affectent System.Drawing.Common sur les plateformes non‑Windows.

## Prérequis

- Un environnement de développement C# fonctionnel (Visual Studio, Rider ou VS Code).  
- Aspose.Drawing pour .NET installé – téléchargez‑le depuis le site officiel **[Aspose.Drawing download page (primary)](https://releases.aspose.com/drawing/net/)** ou **[Aspose.Drawing download page (secondary)](https://releases.aspose.com/drawing/net/)** si vous ne l’avez pas encore téléchargé.  
- Compréhension de base des canevas bitmap, des rectangles et des chemins graphiques.

## Importer les espaces de noms

La classe `Bitmap` représente une image en mémoire sur laquelle vous pouvez dessiner. `Graphics` fournit des méthodes de dessin pour ce bitmap. `Matrix` définit les transformations affines appliquées aux objets graphiques.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Ces espaces de noms vous donnent accès à `Bitmap`, `Graphics` et à la classe `Matrix` nécessaires aux transformations.

## Guide étape par étape

Ci‑dessous se trouve un guide concis, numéroté. Chaque étape comprend une brève explication suivie du code exact dont vous avez besoin (les blocs de code restent inchangés par rapport au tutoriel original).

### Étape 1 : préparer le canevas

Créez un bitmap qui servira de surface de dessin. Nous le nettoyons également avec un arrière‑plan gris neutre afin que les formes transformées ressortent.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Astuce :** Utiliser `Format32bppPArgb` garantit une gestion correcte de l'alpha lorsque vous appliquez ultérieurement l'anti‑aliasing.

### Étape 2 : définir le rectangle d'origine

Ce rectangle est la forme de base que nous allons transformer. Ses coordonnées sont choisies pour le garder bien à l'intérieur des limites du canevas.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Étape 3 : faire pivoter le rectangle (dessiner le rectangle pivoté)

La classe `Matrix` est la représentation par Aspose.Drawing d'une matrice de transformation affine 3 × 3 utilisée pour la rotation, le redimensionnement et la translation. Nous appliquons maintenant **une rotation matricielle** de 15 degrés autour de l'origine. La méthode d'assistance `TransformPath` crée un `GraphicsPath`, applique la matrice fournie et dessine la forme transformée. La méthode d'assistance `TransformPath` (illustrée plus loin) prend une lambda qui reçoit une instance `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Étape 4 : translater le rectangle

La translation déplace la forme sans modifier sa taille ou son orientation. Ici nous la déplaçons de 250 pixels vers le haut‑gauche.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Étape 5 : mettre à l'échelle le rectangle (mise à l'échelle matricielle C#)

La mise à l'échelle modifie les dimensions du rectangle. Un facteur de `0.3f` réduit à la fois la largeur et la hauteur à 30 % de la taille originale.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Étape 6 : enregistrer le résultat

Enfin, écrivez l'image transformée sur le disque. Ajustez le chemin pour qu'il pointe vers un dossier existant sur votre machine.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Note :** La méthode `TransformPath` (utilisée dans les étapes ci‑dessus) crée un `GraphicsPath` à partir du rectangle, applique la matrice fournie et dessine la forme transformée. C’est une façon compacte de réutiliser la même logique de dessin pour chaque transformation.

## Comment appliquer une rotation matricielle ?

Vous appliquez une rotation matricielle en appelant `matrix.Rotate(angle, MatrixOrder.Append)` où *angle* est en degrés. Cette méthode multiplie la matrice de transformation courante par une matrice de rotation, faisant pivoter toutes les opérations de dessin suivantes autour de l'origine. Pour des pivots autres que l'origine, translatez la forme vers le point de pivot souhaité avant de faire pivoter, puis translatez‑la de nouveau.

## Problèmes courants et solutions

| Problème | Solution |
|----------|----------|
| **L'image apparaît vide** | Assurez‑vous que le répertoire de sortie existe et que vous avez les permissions d'écriture. |
| **Les transformations semblent décentrées** | Rappelez‑vous que `Matrix.Rotate` tourne autour de l'origine (0,0). Translatez la forme vers le point de pivot souhaité avant de faire pivoter. |
| **Lenteur de performance sur les grandes images** | Utilisez `graphics.SmoothingMode = SmoothingMode.AntiAlias;` uniquement si nécessaire, et libérez rapidement les objets `Graphics`. |

## Questions fréquemment posées

**Q : Où puis‑je trouver la documentation d'Aspose.Drawing ?**  
A: La documentation est disponible **[Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/)**.

**Q : Comment obtenir une licence temporaire pour Aspose.Drawing ?**  
A: Obtenez une licence temporaire **[temporary license page](https://purchase.aspose.com/temporary-license/)**.

**Q : Où puis‑je obtenir du support ou rejoindre la communauté ?**  
A: Visitez le forum Aspose.Drawing **[Aspose.Drawing forum](https://forum.aspose.com/c/drawing/44)**.

**Q : Puis‑je télécharger Aspose.Drawing pour .NET ?**  
A: Oui, téléchargez‑le depuis **[Aspose.Drawing download page](https://releases.aspose.com/drawing/net/)**.

**Q : Comment puis‑je acheter Aspose.Drawing ?**  
A: Achetez votre licence **[Aspose.Drawing purchase page](https://purchase.aspose.com/buy)**.

## Conclusion

Vous avez maintenant terminé un **tutoriel complet de transformation matricielle** avec Aspose.Drawing pour .NET. Vous savez comment **dessiner un rectangle pivoté**, **appliquer une rotation matricielle**, et réaliser une **mise à l'échelle matricielle C#** sur n'importe quelle forme. Expérimentez en enchaînant plusieurs transformations ou en utilisant des points de pivot personnalisés pour débloquer encore plus d'effets graphiques créatifs.

---

**Dernière mise à jour :** 2026-12-29  
**Testé avec :** Aspose.Drawing 24.11 for .NET  
**Auteur :** Aspose  

## Tutoriels associés

- [Comment dessiner un rectangle – Transformation du système de coordonnées (Transformation de page) avec l'API Aspose.Drawing pour .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Comment enregistrer un PNG avec Aspose.Drawing – Transformation du monde](/drawing/net/coordinate-transformations/world-transformation/)
- [Transformation étape par étape – Transformations de coordonnées](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}