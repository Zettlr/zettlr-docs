---
prev: ./index.md
---

# Sintaxe básica

Esta página descreve a sintaxe básica do Markdown que você pode usar para formatar e compor seus documentos no Zettlr. O Zettlr suporta muitos outros elementos em linha e em bloco, mas eles são descritos nas páginas a seguir.

> [!important]
> Essa sintaxe funcionará na maioria, se não em todos, os outros aplicativos que você já usa ou usará no futuro. Este é o “ponto comum” de todos os aplicativos habilitados para Markdown.

## Visão geral e elementos embutidos

Para formatar documentos Markdown, existem algumas regras básicas de formatação que você deve conhecer e que listamos aqui:

| Formatação | Sintaxe | Saída |
| ----------------- | ----------------------------- | ---------------------------------------- |
| Ênfase | `_itálico_` ou `*itálico*` | *itálico* |
| Negrito | `__negrito__` ou `**negrito**` | **negrito** |
| Link | `[Texto](www.example.com)` | [Texto](http://www.example.com) |
| Imagem | `![Descrição](image.jpg)` | ![Descrição](../img/logo_small.png) |
| Texto monoespaçado | Texto com \`código\`.           | Texto com `código`.                     |
| Cabeçalho | `# Cabeçalho` | **Cabeçalho** |
| Título 2 | `## Título 2` | **Título 2** |
| Título 3 | `### Título 3` | **Título 3** |
| Título 4 | `#### Título 4` | **Título 4** |
| Título 5 | `##### Título 5` | **Título 5** |
| Título 6 | `###### Título 6` | **Título 6** |
| Lista de marcadores | `* Item da lista` (ou `+` ou `-`) | &bullet; Item da lista |
| Lista de itens | `1. Item de lista` (ou `1)`) | 1. Item de lista |
| Comentário | `<!-- Comentado -->` | (Não visível) |
| Linha horizontal | `***` ou `---` | <hr> |
| Citação em bloco | `> Alguma citação` | <blockquote>Alguma citação</blockquote> |

Como você pode ver, esta tabela contém (a) principalmente elementos embutidos e (b) a quantidade de elementos que podem ser contados como sintaxe “básica” é bastante limitada. Originalmente, esse era um recurso para manter a sintaxe limpa, mas isso também demonstra por que havia a necessidade de desenvolver novos elementos sintáticos ao longo do tempo.

> [!tip]
> Os elementos básicos do Markdown são definidos e descritos em detalhes em [CommonMark Spec](https://spec.commonmark.org/0.31.2/).

## Inlines vs. Elementos de Bloco

A sintaxe Markdown pode ser distinguida em elementos “inline” e “block”. Elementos embutidos sempre fazem parte de elementos de bloco, e elementos de bloco normalmente podem conter outros blocos também.

Cada documento é composto por uma série de “blocos,” mais comumente títulos e parágrafos, citações em bloco e listas. Cada bloco pode incluir elementos “inline” (como links, imagens ou ênfase no texto). Além disso, as citações em bloco e os itens da lista podem incluir outros elementos de bloco, enquanto os parágrafos e títulos não.

Os elementos do bloco são divididos usando duas quebras de linha. Isso é diferente dos editores Rich-Text, onde você normalmente pressiona <kbd>Enter</kbd> uma vez para terminar um parágrafo e iniciar o novo. Com Markdown, muitas vezes você pressionará <kbd>Enter</kbd> **duas vezes**.

> [!warning]
> A sintaxe Markdown não prescreve estritamente que você *deve* separar todos os blocos com duas quebras de linha, mas há regras complicadas em que alguns elementos de bloco exigem uma linha vazia, enquanto outros não. Além disso, se você não separar blocos com linhas vazias, isso pode, em alguns casos, levar a uma sintaxe ambígua.
>
> Assim, para simplificar, recomendamos **sempre** que você separe os blocos com linhas vazias pressionando <kbd>Enter</kbd> duas vezes.

## Elementos do bloco

A especificação básica do Markdown define quatro tipos de elementos de bloco que você pode usar.

### Parágrafos

A forma mais simples de elementos de bloco são parágrafos. Os parágrafos são definidos implicitamente simplesmente digitando texto em uma nova linha. Isso inclui elementos embutidos. Por exemplo, se você colocar uma imagem sozinha em uma linha vazia, isso criará um parágrafo cujo único conteúdo é a imagem.

Os parágrafos não podem conter outros elementos de bloco.

### Títulos

Os títulos são a segunda forma mais simples de um elemento de bloco. Um título deve ser independente e é criado acrescentando caracteres `#` à linha. O número de caracteres determina o nível do título. O Markdown permite seis níveis de título diferentes para estruturar seus documentos. Muitas vezes, os títulos de nível 1 (que são precedidos por um único `#`) são usados como títulos de documentos, enquanto os títulos de nível 2 (`##`) são usados como títulos principais em todo o documento. Você pode subdividi-los com títulos de nível 3 (`###`) e assim por diante.

> [!warning]
> Com processadores de texto como Word ou LibreOffice, definir títulos costuma ser complicado, e muitas pessoas simplesmente deixam o texto em negrito para indicar um título. Embora isso funcione visualmente, na verdade não define um título. No mundo Markdown, é comum usar os títulos para gerar um índice automaticamente. No entanto, para que isso funcione, você deve definir títulos usando a sintaxe de título correta. Texto em negrito não criará um título.

Os títulos podem conter outros elementos embutidos, mas não podem conter outros elementos de bloco.

> [!tip]
> Especialmente se você tiver textos de títulos muito longos, pode considerar uma sintaxe alternativa para títulos, chamada [Setext](https://spec.commonmark.org/0.31.2/#setext-headings).. Esses títulos são definidos escrevendo várias linhas de texto, seguidas por uma linha que contém apenas caracteres de sinal negativo (`-`) ou caracteres de sinal igual (`=`). Isso permite que você distribua títulos longos em várias linhas, o que pode tornar o texto mais fácil de ler em editores de texto externos.
>
> Observe, entretanto, que os títulos Setext permitem apenas títulos de nível 1 (com sinais iguais) e 2 (com sinais negativos) e podem tornar o documento ambíguo. É por isso que sempre recomendamos usar títulos regulares usando caracteres hash (`#`). Isso torna tudo um pouco mais simples.

### Citações em bloco

Após parágrafos e títulos, o próximo elemento de bloco comum é uma citação em bloco. Uma citação em bloco é semanticamente definida como uma citação mais longa de outras obras. Em trabalhos acadêmicos, as citações em bloco são frequentemente usadas quando um autor precisa citar uma passagem mais longa do texto. Frases pequenas geralmente são citadas em linha usando aspas.

Como as citações em bloco são estilizadas de tal forma que se destacam em relação ao texto circundante (normalmente por meio de um recuo de texto maior), muitos também usam citações em bloco para qualquer tipo de texto que desejem enfatizar.

Diferentemente de parágrafos e títulos, as citações em bloco podem conter outros blocos, como listas, outras citações em bloco ou blocos de código.

### Listas

Listas são outro elemento de bloco frequentemente usado. As listas vêm em duas variedades: listas ordenadas e listas não ordenadas. Para criar uma lista não ordenada, basta escrever uma série de linhas, cada uma começando com um asterisco (`*`), um sinal de menos (`-`) ou um sinal de mais (`+`). A escolha do caractere de formatação aqui depende de você. Algumas pessoas preferem asteriscos, outras preferem sinais negativos:

```markdown
* Primeiro item da lista
* Segundo item da lista
* Terceiro item da lista
```

Para criar uma lista ordenada, você escreve um número seguido de um ponto final:

```markdown
1. Primeiro item da lista
2. Segundo item da lista
3. Terceiro item da lista
```

> [!note]
> Embora o Zettlr certifique-se de que os itens da sua lista estejam numerados corretamente, isso na verdade não é necessário. Uma lista na qual você simplesmente repete o item `1.` várias vezes ainda será numerada corretamente sempre que você exportar o documento.

As listas também podem conter outros blocos, o que inclui outras listas, citações em bloco ou blocos de código. O caso mais típico é criar listas aninhadas:

```markdown
1. Primeiro item da lista
2. Segundo item da lista
    - Primeiro subitem
    - Segundo subitem
3. Terceiro item da lista
```

> [!caution]
> Ao contrário de outros elementos de bloco, como blockquotes, o recuo é importante para listas. Se você escolher o nível de recuo errado, um elemento que você queria que fizesse parte de um item da lista pode acabar acidentalmente dividindo sua lista em duas. Para saber mais sobre os detalhes da criação de listas complexas, consulte [CommonMark Spec](https://spec.commonmark.org/0.31.2/#lists).

### Blocos de código

O último elemento de bloco “simples” para Markdown são os blocos de código. Os blocos de código são usados principalmente para dois propósitos: digitar literalmente algum código-fonte ou exibir algum bloco de texto espaçado de monotipo.

Para criar um novo bloco de código, você terá que cercá-lo com três ou mais backticks (\`) ou três ou mais caracteres til (`~`). Você também pode criar um bloco de código recuando seu texto em pelo menos quatro espaços.

A menos que você crie um bloco de código com recuo, você pode especificar o idioma do código-fonte para instruir o Zettlr a conduzir o destaque de sintaxe para o idioma especificado.

Exemplo:

::: preview Code Blocks. Click to see the syntax:
```
Este é um bloco de código cercado simples usando backtick
caracteres sem destaque de sintaxe.
```

~~~markdown
Este é um bloco de código cercado usando caracteres *til*,
e que destaca seu conteúdo usando **Markdown**.
~~~

    Este é um bloco de código recuado.
    Ele renderiza como blocos de código cercados,
    mas você não pode especificar uma sintaxe
    destacando a linguagem para isso.
:::

### Código HTML bruto

O elemento de bloco final que a maioria dos aplicativos habilitados para Markdown entende é o código HTML bruto. Como o Markdown foi escrito como uma sintaxe que deveria ser compilada em HTML de qualquer maneira, ele sempre suportou implicitamente código HTML bruto. Para adicionar qualquer HTML arbitrário aos seus documentos, você apenas escreveria os elementos HTML necessários. Quando você exporta um documento para HTML, esses elementos persistem e o analisador não os altera. Como resultado, eles aparecerão como elementos HTML regulares em sua exportação. Isso lhe dá muita liberdade para expressar elementos sintáticos no Markdown que não são suportados pela sintaxe.

Embora isso funcione bem para aplicativos básicos em que seu Markdown é transformado em HTML, isso não funciona se você deseja exportar seus documentos para outro formato, como PDF ou Word.

Por outro lado, esse mesmo princípio se aplica à forma como o Zettlr trata seus documentos. Embora o código HTML não funcione quando você exporta um documento Markdown para PDF, o que *funcionará* é incluir código LaTeX bruto em seus documentos. Este código LaTeX bruto não funcionará se você exportar o documento para HTML; ele será compilado corretamente sempre que você exportar seu documento para PDF.

Você pode usar isso a seu favor: se sabe que exportará seu documento para um arquivo PDF e não para um arquivo HTML, basta adicionar comandos LaTeX sempre que precisar usar um recurso do LaTeX que não pode ser expresso usando a sintaxe Markdown, por exemplo `\pagebreak`s. Assim que você exportar seu trabalho, o compilador reconhecerá esse comando e executará a ação necessária.

> [!caution]
> Embora adicionar elementos personalizados aos seus documentos lhe dê muita liberdade, isso também pode se tornar um problema de segurança. Como o código HTML ou o código LaTeX não são higienizados, isso pode abrir seu computador para atores potencialmente maliciosos. Você pode aprender mais em nossa [Nota sobre segurança](../getting-started/a-note-on-security.md).