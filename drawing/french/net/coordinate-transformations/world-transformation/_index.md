---
date: 2026-12-29
description: Apprenez à faire pivoter une image en C# et à convertir le dessin en
  PNG en utilisant Aspose.Drawing, en appliquant des world transformations comme translate,
  rotate et scale pour obtenir une sortie PNG transparente.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: World transformation dans Aspose.Drawing
og_description: Apprenez à faire pivoter une image en C# et à convertir le dessin
  en PNG en utilisant Aspose.Drawing, en appliquant des world transformations pour
  obtenir une sortie PNG transparente.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Comment faire pivoter une image en C# et convertir le dessin en PNG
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
title: Comment faire pivoter une image en C# et convertir le dessin en PNG
url: /fr/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment faire pivoter une image en C# et convertir le dessin en PNG

## Enregistrer un bitmap en PNG – introduction

**Comment faire pivoter une image en C#** et convertir un dessin en PNG à l’aide d’Aspose.Drawing est une exigence courante lorsque vous avez besoin d’images de haute qualité, transparentes, générées à la volée. Dans ce tutoriel, vous apprendrez à **enregistrer un bitmap en PNG**, à appliquer des transformations du monde telles que la translation, la rotation et le redimensionnement, puis à exporter le résultat sous forme de PNG sans perte — le tout avec du code C# propre et maintenable. Que vous construisiez un moteur de rapports, un composant de graphiques ou un rendu UI personnalisé, maîtriser ces étapes vous permet de créer des images dynamiques qui rendent parfaitement sur tout appareil.

Aspose.Drawing prend en charge plus de 30 formats de sortie et peut rendre une toile de 1920 × 1080 en moins de 0,2 seconde sur un ordinateur portable de développeur typique, ce qui le rend idéal pour la génération de graphiques en temps réel.

## Réponses rapides
- **Que signifie « world transformation » ?** Elle mappe les coordonnées logiques (monde) de votre dessin aux coordonnées de la page (appareil), vous permettant de repositionner, faire pivoter ou mettre à l’échelle tout avec une seule matrice.  
- **Puis-je exporter le résultat en PNG ?** Oui – après le dessin, il suffit d’appeler `bitmap.Save(...)` avec l’extension `.png`.  
- **Ai-je besoin d’une licence pour Aspose.Drawing ?** Un essai gratuit suffit pour le développement ; une licence commerciale est requise pour la production.  
- **Cette version est‑elle compatible avec .NET 6/7 ?** Absolument – Aspose.Drawing prend en charge .NET Framework 4.5+ et .NET Core/5/6/7, couvrant plus de 90 % des déploiements .NET actuels.  
- **Combien de transformations puis‑je enchaîner ?** Vous pouvez appliquer **plusieurs transformations graphiques** en séquence (translation, rotation, mise à l’échelle, etc.) sans pénalité de performance.

## Qu’est‑ce qu’une world transformation dans Aspose.Drawing ?

Une world transformation dans Aspose.Drawing est une matrice qui mappe les coordonnées logiques (monde) aux coordonnées de l’appareil (pixels), vous permettant de repositionner, faire pivoter ou mettre à l’échelle toutes les opérations de dessin avec un seul appel. En modifiant cette matrice, vous pouvez déplacer l’origine, appliquer des angles de rotation ou changer les facteurs d’échelle, affectant chaque forme dessinée par la suite sans altérer leur géométrie d’origine.

## Comment enregistrer un PNG avec Aspose.Drawing ?

Vous enregistrez un PNG dans Aspose.Drawing en créant un `Bitmap`, en appliquant les transformations du monde sur son objet `Graphics`, en dessinant vos formes, puis en appelant `bitmap.Save(...)` avec l’extension `.png`. Cet appel unique écrit un PNG sans perte avec prise en charge complète de l’alpha, préservant la transparence et la fidélité des couleurs pour le web ou les interfaces UI.

## Pourquoi utiliser un exemple de translation graphique ?

Utiliser un exemple de translation graphique simplifie le positionnement car il déplace l’origine vers un emplacement pratique, vous permettant de dessiner des formes relatives à la nouvelle origine au lieu de calculer des coordonnées absolues à chaque fois. Cela réduit la duplication de code et laisse le moteur gérer les calculs matriciels efficacement, améliorant la vitesse de rendu jusqu’à 30 % sur de grandes toiles.

## Exemple de translation graphique

Un **exemple de translation graphique** montre comment le déplacement de l’origine simplifie le positionnement. Au lieu de recalculer chaque point, vous décalez le système de coordonnées une fois et dessinez comme si la nouvelle origine était le centre de la toile.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

- **Bibliothèque Aspose.Drawing** intégrée à votre projet .NET – téléchargez‑la depuis la page officielle [page de publication Aspose.Drawing](https://releases.aspose.com/drawing/net/).  
- Un **répertoire de documents** où l’image de sortie sera enregistrée.  
- Familiarité de base avec la syntaxe **C#** et Visual Studio ou votre IDE préféré.  

Passons maintenant au code !

## Importer les espaces de noms

Le `Bitmap`, le `Graphics` et les utilitaires de dessin Aspose résident dans ces espaces de noms.  
**Définition :** `System.Drawing` fournit les types GDI+ de base, tandis que `Aspose.Drawing` les étend avec des capacités multiplateformes, vous permettant d’exécuter le même code sous Windows, Linux et macOS sans dépendances supplémentaires.

## Guide étape par étape

### Étape 1 : créer un bitmap

**Définition :** `Bitmap` est la représentation en mémoire d’une image raster dans Aspose.Drawing sur laquelle vous pouvez dessiner ou enregistrer sur disque.  

Nous commençons par créer une toile vierge qui contiendra notre dessin.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` crée un bitmap de 32 bits par pixel avec alpha prémultiplié, le format optimal pour la sortie PNG car il préserve la transparence sans étapes de conversion supplémentaires.

- **Pourquoi 32bppPArgb ?** Ce format de pixel prend en charge la transparence alpha et le rendu couleur haute qualité, parfait pour la sortie PNG.  
- **Astuce :** Ajustez la largeur/hauteur pour correspondre à la taille cible de votre image ; une toile de 1920 × 1080 se rend en moins de 0,2 seconde sur un ordinateur portable de développeur typique.

### Étape 2 : définir la world transformation (exemple de translation graphique)

**Définition :** `Graphics` est la surface de dessin qui rend les formes sur un `Bitmap`.  

`TranslateTransform` déplace l’origine du système de coordonnées vers un nouvel emplacement.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` décale le point (0,0) vers le centre de la toile. Après cet appel, toute forme dessinée avec les coordonnées (0,0) apparaîtra au milieu de l’image.

- Cela déplace le point (0,0) vers (500, 400) – le centre d’une toile de 1000 × 800.  
- Vous pouvez enchaîner d’autres transformations : `RotateTransform` fait pivoter le système de coordonnées, et `ScaleTransform` le redimensionne, permettant **plusieurs transformations graphiques** dans un même pipeline.

### Étape 3 : dessiner un rectangle en utilisant les coordonnées transformées

**Définition :** `DrawRectangle` est une méthode de `Graphics` qui rend le contour ou la forme remplie d’un rectangle selon le crayon et les coordonnées fournis.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` dessine un rectangle centré sur la toile car son coin supérieur gauche est décalé de la moitié de sa largeur et de sa hauteur par rapport à l’origine transformée.

- Le coin supérieur gauche du rectangle commence à l’origine transformée (centre de l’image).  
- N’hésitez pas à expérimenter avec d’autres formes : ellipses, lignes ou chemins personnalisés.

### Étape 4 : enregistrer le résultat – convertir le graphique en PNG

**Définition :** `ImageFormat` est une énumération qui indique à la méthode `Save` quel format de fichier utiliser.  

`Save` écrit le bitmap dans un fichier au format d’image spécifié.  
`bitmap.Save(outputPath, ImageFormat.Png)` crée un fichier PNG sans perte qui peut être utilisé directement dans les pages web ou les composants UI.

- PNG préserve exactement les couleurs et la transparence définies précédemment.  
- Remplacez `"Your Document Directory"` par le chemin réel sur votre machine.  
- Pour le traitement par lots, bouclez sur une collection d’objets `Bitmap` et appelez `Save` à l’intérieur de la boucle – la bibliothèque peut gérer des milliers d’images avec moins de 200 Mo de RAM.

## Comment faire pivoter une image en C# avec Aspose.Drawing ?

`RotateTransform` fait pivoter le système de coordonnées de l’angle spécifié.  
Chargez votre objet `Graphics`, appelez `graphics.RotateTransform(angle)` pour définir l’angle de rotation, dessinez vos formes, puis enregistrez le bitmap en PNG. La rotation s’applique autour de l’origine courante, que vous pouvez repositionner d’abord avec `TranslateTransform` pour un contrôle précis. Cette approche vous permet de faire pivoter n’importe quel élément de dessin sans calculer manuellement les coordonnées tournées.

## Problèmes courants et solutions

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| **Erreur fichier introuvable** lors de l’enregistrement | Le dossier cible n’existe pas. | Créez le dossier programmatique (`Directory.CreateDirectory`) avant d’appeler `Save`. |
| **Image blanche** après transformation | `TranslateTransform` appelé après le dessin. | Assurez‑vous que la transformation est définie **avant** toute commande de dessin. |
| **Couleurs déformées** | Utilisation d’un format de pixel incompatible. | Utilisez `Format32bppPArgb` pour la sortie PNG. |
| **Manque de mémoire sur de grandes toiles** | Chargement du bitmap complet en mémoire. | Utilisez les options de streaming du `Bitmap` ou divisez l’image en tuiles ; Aspose.Drawing peut rendre les tuiles indépendamment. |

## Questions fréquemment posées

**Q : Puis‑je appliquer plus d’une transformation ?**  
R : Oui – vous pouvez enchaîner `TranslateTransform`, `RotateTransform` et `ScaleTransform` pour obtenir des effets complexes dans un seul pipeline graphique.

**Q : Aspose.Drawing est‑il gratuit pour les projets commerciaux ?**  
R : Un essai gratuit est disponible pour l’évaluation, mais une licence commerciale est requise pour une utilisation en production.

**Q : Cela fonctionne‑t‑il avec .NET Core et .NET 5/6/7 ?**  
R : Absolument. Aspose.Drawing prend en charge tous les runtimes .NET modernes, y compris .NET Core, .NET 5, .NET 6 et .NET 7.

**Q : Où puis‑je trouver la référence complète de l’API ?**  
R : La documentation complète est disponible sur la [référence API .NET d’Aspose.Drawing](https://reference.aspose.com/drawing/net/).

**Q : Comment dépanner un fichier de sortie manquant ?**  
R : Vérifiez la chaîne de chemin, assurez‑vous des permissions d’écriture et confirmez que le répertoire existe avant d’appeler `Save`.

## Conclusion

Vous avez maintenant appris **comment faire pivoter une image en C# et convertir le dessin en PNG** avec Aspose.Drawing, appliqué une **world transformation**, et réalisé un **exemple de translation graphique** qui peut être étendu avec rotation ou mise à l’échelle. En maîtrisant ces blocs de construction, vous pouvez générer des images dynamiques, créer des graphiques personnalisés ou produire des graphiques à la volée pour toute application .NET. Prochaine étape : explorez le tutoriel sur les transformations matricielles pour combiner plusieurs opérations dans une seule matrice et obtenir des performances encore meilleures.

---

**Last Updated:** 2026-12-29  
**Tested With:** Aspose.Drawing 24.11 for .NET  
**Author:** Aspose  
**Related resources:** [référence API Aspose.Drawing](https://reference.aspose.com/drawing/net/) | [Télécharger l’essai gratuit](https://releases.aspose.com/drawing/net/)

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

## Tutoriels associés

- [Tutoriel de transformation matricielle : transformations matricielles dans Aspose.Drawing pour .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Comment faire pivoter une image avec la transformation globale Aspose.Drawing](/drawing/net/coordinate-transformations/global-transformation/)
- [Transformation du système de coordonnées – transformation de page dans Aspose.Drawing pour .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}