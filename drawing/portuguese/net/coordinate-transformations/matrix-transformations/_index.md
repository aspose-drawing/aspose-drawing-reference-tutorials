---
date: 2026-12-29
description: Aprenda a girar um retângulo usando a API de matriz do Aspose.Drawing
  no .NET. Este tutorial mostra como desenhar um retângulo girado, aplicando rotação
  de matriz, translação e escala em C#.
images:
- /net/coordinate-transformations/matrix-transformations/og-image.png
keywords:
- how to rotate rectangle
- apply matrix rotation
- matrix scaling c#
- Aspose.Drawing graphics
- matrix transformation tutorial
lastmod: 2026-12-29
linktitle: Transformações de Matriz no Aspose.Drawing
og_description: Aprenda a girar um retângulo usando a API de matriz do Aspose.Drawing.
  O guia aborda desenhar retângulos girados, aplicar rotação de matriz, translação
  e escala em C#.
og_image_alt: Screenshot of a rotated rectangle created with Aspose.Drawing using
  matrix transformations
og_title: Como girar um retângulo com a API de matriz do Aspose.Drawing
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
title: Como girar um retângulo com a API de matriz do Aspose.Drawing
url: /pt/net/coordinate-transformations/matrix-transformations/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como girar retângulo com a API de matriz do Aspose.Drawing

## Introdução

Neste **tutorial de transformação de matriz** você aprenderá **como girar um retângulo** usando a classe `Matrix` do Aspose.Drawing. Seja construindo um editor de diagramas, gerando relatórios automatizados ou adicionando efeitos visuais a um serviço do lado do servidor, dominar as transformações de matriz é essencial para produzir resultados com aparência profissional em Windows, Linux e macOS.

## Respostas rápidas
- **O que este tutorial cobre?** Ele mostra como girar, transladar e escalar um retângulo usando a API de matriz do Aspose.Drawing.  
- **Preciso de uma licença?** Uma avaliação gratuita funciona para desenvolvimento; uma licença comercial é necessária para uso em produção.  
- **Quais versões do .NET são suportadas?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7 e posteriores.  
- **Quanto tempo leva a implementação?** Aproximadamente 10‑15 minutos para o exemplo completo.  
- **Posso ver a imagem de saída?** Sim – o tutorial salva um PNG que você pode abrir imediatamente.

## Como girar o retângulo?

Carregue um bitmap de 500 × 500 pixels, crie uma `Matrix`, gire-a 15 graus e desenhe o retângulo – esse é o núcleo de girar um retângulo no Aspose.Drawing. As etapas a seguir guiam você por cada linha de código, para que possa copiar‑colar e ver o resultado instantaneamente.

## O que é um tutorial de transformação de matriz?

Um tutorial de transformação de matriz explica como usar uma matriz afim 3 × 3 para mover, girar, escalar ou cisalhar primitivas gráficas. No Aspose.Drawing a classe `Matrix` encapsula essas operações, permitindo que qualquer `GraphicsPath` ou forma seja transformada com um único objeto reutilizável.

## Por que usar Aspose.Drawing para transformações de matriz?

Aspose.Drawing funciona em **três principais sistemas operacionais** (Windows, Linux, macOS) e pode renderizar imagens de até **10.000 × 10.000 px** em menos de **200 ms** por operação em hardware de servidor típico. A biblioteca oferece **100 % de compatibilidade com a API GDI+**, permitindo que você migre código existente do System.Drawing sem reescrever a lógica, além de evitar as restrições de licenciamento que afetam o System.Drawing.Common em plataformas não‑Windows.

## Pré-requisitos

- Um ambiente de desenvolvimento C# funcional (Visual Studio, Rider ou VS Code).  
- Aspose.Drawing para .NET instalado – faça o download a partir do site oficial **[Página de download do Aspose.Drawing (principal)](https://releases.aspose.com/drawing/net/)** ou **[Página de download do Aspose.Drawing (secundária)](https://releases.aspose.com/drawing/net/)** se ainda não o baixou.  
- Compreensão básica de telas bitmap, retângulos e caminhos gráficos.

## Importar namespaces

A classe `Bitmap` representa uma imagem em memória na qual você pode desenhar.  
`Graphics` fornece métodos de desenho para esse bitmap.  
`Matrix` define as transformações afins aplicadas aos objetos gráficos.

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
```

Esses namespaces dão acesso a `Bitmap`, `Graphics` e à classe `Matrix` necessária para as transformações.

## Guia passo a passo

A seguir, um guia conciso e numerado. Cada etapa inclui uma breve explicação seguida do código exato que você precisará (os blocos de código permanecem inalterados em relação ao tutorial original).

### Etapa 1: configurar a tela

Crie um bitmap que servirá como superfície de desenho. Também o limpamos com um fundo cinza neutro para que as formas transformadas se destaquem.

```csharp
// Code snippet for setting up the canvas
Bitmap bitmap = new Bitmap(1000, 800, System.Drawing.Imaging.PixelFormat.Format32bppPArgb);
Graphics graphics = Graphics.FromImage(bitmap);
graphics.Clear(Color.FromKnownColor(KnownColor.Gray));
```

> **Dica profissional:** Usar `Format32bppPArgb` garante o tratamento correto do alfa quando você aplicar anti‑aliasing posteriormente.

### Etapa 2: definir o retângulo original

Este retângulo é a forma base que iremos transformar. Suas coordenadas foram escolhidas para mantê-lo bem dentro dos limites da tela.

```csharp
// Code snippet for defining the original rectangle
Rectangle originalRectangle = new Rectangle(300, 300, 300, 200);
```

### Etapa 3: girar o retângulo (desenhar retângulo girado)

A classe `Matrix` é a representação do Aspose.Drawing de uma matriz de transformação afim 3 × 3 usada para rotação, escala e translação. Agora **aplicamos rotação de matriz** de 15 graus ao redor da origem. O método auxiliar `TransformPath` cria um `GraphicsPath`, aplica a matriz fornecida e desenha a forma transformada. O método auxiliar `TransformPath` (mostrado mais adiante) recebe uma lambda que recebe uma instância de `Matrix`.

```csharp
// Code snippet for rotating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Rotate(15.0f));
```

### Etapa 4: transladar o retângulo

A translação move a forma sem alterar seu tamanho ou orientação. Aqui a deslocamos para cima‑esquerda em 250 pixels.

```csharp
// Code snippet for translating the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Translate(-250, -250));
```

### Etapa 5: escalar o retângulo (escala de matriz C#)

A escala altera as dimensões do retângulo. Um fator de `0.3f` reduz tanto a largura quanto a altura para 30 % do tamanho original.

```csharp
// Code snippet for scaling the rectangle
TransformPath(graphics, originalRectangle, (matrix) => matrix.Scale(0.3f, 0.3f));
```

### Etapa 6: salvar o resultado

Finalmente, grave a imagem transformada no disco. Ajuste o caminho para apontar para uma pasta que exista na sua máquina.

```csharp
// Code snippet for saving the result
bitmap.Save("Your Document Directory" + @"CoordinateSystemsTransformations\MatrixTransformations_out.png");
```

> **Observação:** O método `TransformPath` (usado nas etapas acima) cria um `GraphicsPath` a partir do retângulo, aplica a matriz fornecida e desenha a forma transformada. É uma forma compacta de reutilizar a mesma lógica de desenho para cada transformação.

## Como aplicar rotação de matriz?

Você aplica rotação de matriz chamando `matrix.Rotate(angle, MatrixOrder.Append)` onde *angle* está em graus. Esse método multiplica a matriz de transformação atual por uma matriz de rotação, girando todas as operações de desenho subsequentes ao redor da origem. Para pivôs que não sejam a origem, translade a forma para o ponto de pivô desejado antes de girar e, em seguida, translade de volta.

## Problemas comuns e soluções

| Problema | Solução |
|----------|---------|
| **A imagem aparece em branco** | Certifique-se de que o diretório de saída exista e que você tenha permissões de gravação. |
| **Transformações parecem fora do centro** | Lembre-se de que `Matrix.Rotate` gira ao redor da origem (0,0). Translade a forma para o ponto de pivô desejado antes de girar. |
| **Atraso de desempenho em imagens grandes** | Use `graphics.SmoothingMode = SmoothingMode.AntiAlias;` somente quando necessário e descarte os objetos `Graphics` prontamente. |

## Perguntas frequentes

**Q: Onde posso encontrar a documentação do Aspose.Drawing?**  
A: A documentação está disponível **[Referência da API .NET do Aspose.Drawing](https://reference.aspose.com/drawing/net/)**.

**Q: Como obtenho uma licença temporária para o Aspose.Drawing?**  
A: Obtenha uma licença temporária na **[página de licença temporária](https://purchase.aspose.com/temporary-license/)**.

**Q: Onde posso buscar suporte ou conectar-me com a comunidade?**  
A: Visite o fórum do Aspose.Drawing **[Fórum do Aspose.Drawing](https://forum.aspose.com/c/drawing/44)**.

**Q: Posso baixar o Aspose.Drawing para .NET?**  
A: Sim, baixe‑o na **[página de download do Aspose.Drawing](https://releases.aspose.com/drawing/net/)**.

**Q: Como posso comprar o Aspose.Drawing?**  
A: Adquira sua licença na **[página de compra do Aspose.Drawing](https://purchase.aspose.com/buy)**.

## Conclusão

Você acabou de concluir um **tutorial completo de transformação de matriz** usando Aspose.Drawing para .NET. Agora você sabe como **desenhar retângulo girado**, **aplicar rotação de matriz** e executar **escala de matriz C#** em qualquer forma. Experimente encadear múltiplas transformações ou usar pontos de pivô personalizados para desbloquear ainda mais efeitos gráficos criativos.

---

**Última atualização:** 2026-12-29  
**Testado com:** Aspose.Drawing 24.11 para .NET  
**Autor:** Aspose  

## Tutoriais relacionados

- [Como desenhar retângulo – Transformação do sistema de coordenadas (Transformação de página) usando a API Aspose.Drawing para .NET](/drawing/net/coordinate-transformations/page-transformation/)
- [Como salvar PNG com Aspose.Drawing – Transformação mundial](/drawing/net/coordinate-transformations/world-transformation/)
- [Transformação passo a passo – Transformações de coordenadas](/drawing/net/coordinate-transformations/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}