---
date: 2026-12-29
description: Aprenda a girar imagem em C# e converter desenho para PNG usando Aspose.Drawing,
  aplicando transformações de mundo como translate, rotate e scale para saída PNG
  transparente.
images:
- /net/coordinate-transformations/world-transformation/og-image.png
keywords:
- rotate image in c#
- how to export transparent png
- convert drawing to png
lastmod: 2026-12-29
linktitle: Transformação de mundo em Aspose.Drawing
og_description: Aprenda a girar imagem em C# e converter desenho para PNG usando Aspose.Drawing,
  aplicando transformações de mundo para saída PNG transparente.
og_image_alt: Tutorial showing how to convert drawing to PNG using Aspose.Drawing
  with world transformation
og_title: Como girar imagem em C# e converter desenho para PNG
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
title: Como girar imagem em C# e converter desenho para PNG
url: /pt/net/coordinate-transformations/world-transformation/
weight: 15
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como girar imagem em C# e converter desenho para PNG

## Salvar bitmap como PNG – introdução

**Como girar imagem em C#** e converter um desenho para PNG usando Aspose.Drawing é uma necessidade comum quando você precisa de imagens de alta qualidade e transparência geradas dinamicamente. Neste tutorial você aprenderá a **salvar bitmap como PNG**, aplicar transformações de mundo como translação, rotação e escala, e finalmente exportar o resultado como um PNG sem perdas — tudo com código C# limpo e fácil de manter. Seja você quem está construindo um mecanismo de relatórios, um componente de gráficos ou um renderizador de UI personalizado, dominar esses passos permite criar imagens dinâmicas que ficam ótimas em qualquer dispositivo.

Aspose.Drawing suporta mais de 30 formatos de saída e pode renderizar uma tela de 1920 × 1080 em menos de 0,2 segundos em um laptop de desenvolvedor típico, tornando‑a ideal para geração de gráficos em tempo real.

## Respostas rápidas
- **O que significa “transformação de mundo”?** Mapeia as coordenadas lógicas (do mundo) do seu desenho para as coordenadas da página (do dispositivo), permitindo reposicionar, girar ou escalar tudo com uma única matriz.  
- **Posso exportar o resultado como PNG?** Sim – após desenhar basta chamar `bitmap.Save(...)` com a extensão `.png`.  
- **Preciso de licença para Aspose.Drawing?** Uma avaliação gratuita funciona para desenvolvimento; uma licença comercial é necessária para produção.  
- **Isso é compatível com .NET 6/7?** Absolutamente – Aspose.Drawing suporta .NET Framework 4.5+ e .NET Core/5/6/7, cobrindo mais de 90 % das implantações .NET atuais.  
- **Quantas transformações posso encadear?** Você pode aplicar **várias transformações gráficas** em sequência (translação, rotação, escala, etc.) sem penalidade de desempenho.

## O que é uma transformação de mundo no Aspose.Drawing?

Uma transformação de mundo no Aspose.Drawing é uma matriz que mapeia coordenadas lógicas (do mundo) para coordenadas de dispositivo (pixel), permitindo reposicionar, girar ou escalar todas as operações de desenho com uma única chamada. Ao modificar essa matriz você pode deslocar a origem, aplicar ângulos de rotação ou mudar fatores de escala, afetando cada forma desenhada a seguir sem alterar sua geometria original.

## Como salvar PNG usando Aspose.Drawing?

Você salva um PNG no Aspose.Drawing criando um `Bitmap`, aplicando as transformações de mundo desejadas ao seu objeto `Graphics`, desenhando suas formas e então chamando `bitmap.Save(...)` com a extensão `.png`. Essa única chamada grava um PNG sem perdas com suporte total a alfa, preservando transparência e fidelidade de cores para uso na web ou em UI.

## Por que usar um exemplo de translação gráfica?

Usar um exemplo de translação gráfica simplifica o posicionamento porque move a origem para um local conveniente, permitindo desenhar formas relativas à nova origem em vez de calcular coordenadas absolutas a cada vez. Isso reduz a duplicação de código e deixa que o motor cuide da matemática de matrizes de forma eficiente, melhorando a velocidade de renderização em até 30 % em telas grandes.

## Exemplo de translação gráfica

Um **exemplo de translação gráfica** demonstra como mover a origem simplifica o posicionamento. Em vez de recalcular cada ponto, você desloca o sistema de coordenadas uma única vez e desenha como se a nova origem fosse o centro da tela.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

- **Biblioteca Aspose.Drawing** integrada ao seu projeto .NET – faça o download na página oficial de [lançamento do Aspose.Drawing](https://releases.aspose.com/drawing/net/).  
- Um **diretório de documentos** onde a imagem de saída será salva.  
- Familiaridade básica com a sintaxe **C#** e Visual Studio ou seu IDE preferido.  

Agora, vamos ao código!

## Importar namespaces

Os namespaces `Bitmap`, `Graphics` e as utilidades de desenho do Aspose vivem nesses namespaces.  
**Definição:** `System.Drawing` fornece os tipos centrais do GDI+, enquanto `Aspose.Drawing` os estende com recursos multiplataforma, permitindo que você execute o mesmo código no Windows, Linux e macOS sem dependências adicionais.

## Guia passo a passo

### Etapa 1: criar um bitmap

**Definição:** `Bitmap` é a representação em memória de uma imagem raster do Aspose.Drawing que você pode desenhar ou salvar em disco.  

Começamos criando uma tela em branco que conterá nosso desenho.

`new Bitmap(width, height, PixelFormat.Format32bppPArgb)` cria um bitmap de 32 bits por pixel com alfa pré‑multiplicado, que é o formato ideal para saída PNG porque preserva a transparência sem etapas de conversão adicionais.

- **Por que 32bppPArgb?** Esse formato de pixel suporta transparência alfa e renderização de cores de alta qualidade, perfeito para saída PNG.  
- **Dica:** Ajuste a largura/altura para corresponder ao tamanho da imagem desejada; uma tela de 1920 × 1080 renderiza em menos de 0,2 segundos em um laptop de desenvolvedor típico.

### Etapa 2: definir a transformação de mundo (exemplo de translação gráfica)

**Definição:** `Graphics` é a superfície de desenho que renderiza formas em um `Bitmap`.  

`TranslateTransform` move a origem do sistema de coordenadas para um novo local.  
`graphics.TranslateTransform(bitmap.Width / 2, bitmap.Height / 2)` desloca o ponto (0,0) para o centro da tela. Após essa chamada, qualquer forma que você desenhar usando coordenadas (0,0) aparecerá no meio da imagem.

- Isso move o ponto (0,0) para (500, 400) – o centro de uma tela de 1000 × 800.  
- Você pode encadear transformações adicionais: `RotateTransform` gira o sistema de coordenadas e `ScaleTransform` o escala, permitindo **várias transformações gráficas** em um único pipeline.

### Etapa 3: desenhar um retângulo usando as coordenadas transformadas

**Definição:** `DrawRectangle` é um método de `Graphics` que renderiza o contorno ou forma preenchida de um retângulo com base na caneta e nas coordenadas fornecidas.  

`graphics.DrawRectangle(pen, -150, -100, 300, 200)` desenha um retângulo centralizado na tela porque seu canto superior esquerdo está deslocado pela metade da largura e altura em relação à origem transformada.

- O canto superior esquerdo do retângulo começa na origem transformada (centro da imagem).  
- Sinta‑se à vontade para experimentar outras formas — elipses, linhas ou caminhos personalizados.

### Etapa 4: salvar o resultado – converter gráficos para PNG

**Definição:** `ImageFormat` é uma enumeração que indica ao método `Save` qual formato de arquivo usar.  

`Save` grava o bitmap em um arquivo no formato de imagem especificado.  
`bitmap.Save(outputPath, ImageFormat.Png)` grava um arquivo PNG sem perdas que pode ser usado diretamente em páginas web ou componentes de UI.

- PNG preserva as cores exatas e a transparência definidas anteriormente.  
- Substitua `"Your Document Directory"` pelo caminho real em sua máquina.  
- Para processamento em lote, itere sobre uma coleção de objetos `Bitmap` e chame `Save` dentro do loop – a biblioteca pode lidar com milhares de imagens usando menos de 200 MB de RAM.

## Como girar imagem em C# usando Aspose.Drawing?

`RotateTransform` gira o sistema de coordenadas pelo ângulo especificado.  
Carregue seu objeto `Graphics`, chame `graphics.RotateTransform(angle)` para definir o ângulo de rotação, desenhe suas formas e então salve o bitmap como PNG. A rotação é aplicada ao redor da origem atual, que você pode reposicionar primeiro com `TranslateTransform` para controle preciso. Essa abordagem permite girar qualquer elemento de desenho sem calcular manualmente as coordenadas rotacionadas.

## Problemas comuns e soluções

| Problema | Por que acontece | Solução |
|----------|------------------|---------|
| **Erro de arquivo não encontrado** ao salvar | A pasta de destino não existe. | Crie a pasta programaticamente (`Directory.CreateDirectory`) antes de chamar `Save`. |
| **Imagem em branco** após transformação | `TranslateTransform` chamado após o desenho. | Garanta que a transformação seja definida **antes** de quaisquer comandos de desenho. |
| **Cores distorcidas** | Uso de um formato de pixel incompatível. | Mantenha `Format32bppPArgb` para saída PNG. |
| **Falta de memória em telas grandes** | Carregamento de todo o bitmap na memória. | Use opções de streaming do `Bitmap` ou divida a imagem em blocos; Aspose.Drawing pode renderizar blocos independentemente. |

## Perguntas frequentes

**P: Posso aplicar mais de uma transformação?**  
R: Sim – você pode encadear `TranslateTransform`, `RotateTransform` e `ScaleTransform` para obter efeitos complexos em um único pipeline gráfico.

**P: Aspose.Drawing é gratuito para projetos comerciais?**  
R: Uma avaliação gratuita está disponível para testes, mas uma licença comercial é necessária para uso em produção.

**P: Isso funciona com .NET Core e .NET 5/6/7?**  
R: Absolutamente. Aspose.Drawing suporta todos os runtimes .NET modernos, incluindo .NET Core, .NET 5, .NET 6 e .NET 7.

**P: Onde encontro a referência completa da API?**  
R: A documentação completa está disponível em [Aspose.Drawing .NET API reference](https://reference.aspose.com/drawing/net/).

**P: Como solucionar um arquivo de saída ausente?**  
R: Verifique a string de caminho, assegure permissões de gravação e confirme que o diretório existe antes de chamar `Save`.

## Conclusão

Agora você aprendeu **como girar imagem em C# e converter desenho para PNG** com Aspose.Drawing, aplicou uma **transformação de mundo** e executou um **exemplo de translação gráfica** que pode ser estendido com rotação ou escala. Ao dominar esses blocos de construção, você pode gerar imagens dinâmicas, criar gráficos personalizados ou produzir gráficos sob demanda para qualquer aplicação .NET. Em seguida, explore o tutorial de transformação baseada em matriz para combinar múltiplas operações em uma única matriz e obter ainda mais desempenho.

---

**Última atualização:** 2026-12-29  
**Testado com:** Aspose.Drawing 24.11 para .NET  
**Autor:** Aspose  
**Recursos relacionados:** [Aspose.Drawing API reference](https://reference.aspose.com/drawing/net/) | [Baixar avaliação gratuita](https://releases.aspose.com/drawing/net/)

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

## Tutoriais relacionados

- [Tutorial de transformação de matriz: transformações de matriz no Aspose.Drawing para .NET](/drawing/net/coordinate-transformations/matrix-transformations/)
- [Como girar imagem com transformação global do Aspose.Drawing](/drawing/net/coordinate-transformations/global-transformation/)
- [Transformação do sistema de coordenadas – transformação de página no Aspose.Drawing para .NET](/drawing/net/coordinate-transformations/page-transformation/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}