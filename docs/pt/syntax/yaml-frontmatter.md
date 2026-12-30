---
next: ../language-style/index.md
---

# Matéria Frontal YAML

Assim como o Pandoc, o Zettlr oferece suporte a frontmatches YAML para seus arquivos Markdown. Um [YAML front matter](https://pandoc.org/MANUAL.html#extension-yaml_metadata_block) é uma série de metavariáveis que descrevem informações do documento que normalmente não fazem parte do conteúdo do texto em si, como autores, palavras-chave e um título.

Os assuntos frontais do YAML podem ser definidos no início de um arquivo, começando na primeira linha com três traços (`---`) e terminando o assunto frontal com três traços ou três pontos (a variante anterior é mais comum). Eles contêm YAML válido e podem ser usados para definir variáveis arbitrárias. Eles são úteis para uma variedade de casos de uso.

::: tip
Para uma documentação mais concisa do que você pode fazer com questões frontais do YAML, consulte a [documentação do Pandoc](https://pandoc.org/MANUAL.html#extension-yaml_metadata_block).
:::

## Definindo uma matéria frontal YAML

Os assuntos frontais do YAML podem ser definidos em qualquer lugar do documento, mas é mais comum definir um bloco de metadados no início de um documento. O Zettlr suporta destaque de sintaxe para blocos frontais YAML que ocorrem no início do arquivo.

Esse assunto frontal deve começar com três traços (`---`) na primeira linha do documento e terminar com três traços ou três pontos em uma única linha. Nesse meio tempo, o Zettlr aplicará destaque de sintaxe YAML. Para um guia completo sobre como escrever YAML, [veja a especificação](https://yaml.org/spec/1.2/spec.html).

Um front matter YAML válido para uma exportação Pandoc poderia ser assim:

```yaml
---
title: "Título do seu documento"
keywords:
  - Uma palavra-chave
  - Outra palavra-chave
author:
  - A equipe Zettlr
---
```

::: warning
A indentação é importante para o código YAML. Você deve usar espaços, não tabulações, e prestar atenção especial a isso. 
:::

## Arquivos Front Matters versus Defaults

Front matters pode ser usado para substituir padrões definidos internamente pelo Pandoc ou um dos arquivos padrão que o Zettlr usa para exportar seus arquivos. Para obter mais informações, leia a [documentação sobre arquivos padrão](../export/defaults-files.md) para evitar confusão!

::: tip
Cabeça erguida! Você pode especificar variáveis no frontmatter de um arquivo ou em um arquivo padrão (ou perfil de exportação). Se você especificar uma variável no frontmatter, ela será válida apenas para esse arquivo, mas se você especificá-la em um perfil, ela será válida para todos os arquivos que você exportar com ela. Em um perfil, você precisa especificar uma variável front matter sob a chave `metadata`. Por fim, há variáveis que só têm efeito em perfis, mas não em questões iniciais.
:::

## Variáveis importantes da matéria frontal

O assunto principal serve para armazenar muitas informações úteis para o Zettlr e o Pandoc. Com esse front matter, você pode controlar muitos aspectos de como seu documento será renderizado, como o local a ser usado ou uma lista de referências que você não cita no texto principal. O Zettlr pode entender um subconjunto dessas variáveis para mostrar informações adicionais em todo o programa.

Para obter uma lista completa das variáveis disponíveis e mais instruções sobre como usar essas variáveis, consulte a [seção sobre blocos de metadados](https://pandoc.org/MANUAL.html#metadata-blocks) no manual Pandoc, bem como o [manual para Pandoc citeproc](https://github.com/jgm/pandoc-citeproc/blob/master/man/pandoc-citeproc.1.md).

::: tip
Nesta página, listamos apenas certas variáveis importantes para uso com o Pandoc, mas os front matters YAML também são suportados por outros mecanismos, como o [Jekyll static site generator](https://jekyllrb.com/docs/front-matter/).. Portanto, se você planeja usar uma ferramenta diferente para converter seus arquivos Markdown, consulte a documentação deles para obter uma lista de variáveis disponíveis.
:::

::: note
Muitas vezes, o formato das variáveis pode mudar, mesmo entre modelos. Por exemplo, a variável `author` pode receber uma lista de strings ou objetos com nomes, afiliações e endereços de e-mail. Consulte sempre a documentação do modelo ou do mecanismo para saber a sintaxe correta.
:::

### `título`

Contém o título final do documento. Isto é útil porque os títulos do nível 1 não pretendem, estritamente falando, denotar o *título* de um documento, mas sim a ordem superior das seções do documento.

Esta variável substituirá o nome do arquivo em vários lugares onde o Zettlr exibe o nome do arquivo (como a lista de arquivos e a barra de guias do documento).

### `autor`

Use este campo para especificar os autores de um arquivo. Esta é uma lista de nomes simples ou nomes de autores com afiliações. Esta variável será usada, por exemplo, para gerar uma página de título sobre exportações de PDF.

Ambas as variantes a seguir podem estar corretas e são usadas em modelos diferentes:

```yaml
author:
  - Autor um
  - Autor dois
author:
  - name: Autor um
    affiliation: Universidade X
  - name: Autor dois
    affiliation: Universidade Y
```

::: note
Observe o recuo da propriedade `affiliation`: ele se alinha com a propriedade `name`.
:::

### `keywords` / `tags`

A variável `keywords` contém palavras-chave, ou tags, que podem ser usadas pelo Pandoc. Muitos outros mecanismos também suportam a variável `tags`. O Zettlr reconhece ambas as propriedades e tratará ambas como descrições válidas de tags para seu arquivo.

Essas propriedades também podem ser usadas para contornar uma restrição das tags comuns no texto suportadas pelo Zettlr: você pode definir palavras-chave arbitrárias que também podem incluir espaços. Essas palavras-chave são reconhecidas pelo Zettlr e adicionadas à lista de tags do arquivo.

### `lang`

Esta variável controla o local a ser usado durante a exportação (citações, aspas e pontuação). Por padrão, o Pandoc usará `en-US`. Por exemplo, a pontuação em inglês britânico será convertida para os padrões de pontuação em inglês dos EUA durante o processo de exportação, a menos que `lang: en-GB` esteja definido.

Também é útil para controlar em qual idioma as referências do seu arquivo aparecerão.  Se você não definir essa variável, o idioma das referências será retirado do campo de idioma padrão no estilo CSL usado, o que pode ser indesejável caso seu texto esteja em um idioma diferente.

Os valores válidos para este campo são identificadores de idioma compatíveis com [BCP-47](https://tools.ietf.org/html/bcp47) (por exemplo, `en-US`, `de-AT` ou `it`).

### `bibliography`

Esta variável permite especificar um ficheiro bibliográfico apenas para o ficheiro dado. Pode ser uma string (arquivo único) ou uma lista de vários arquivos.

O Zettlr mudará automaticamente para essa bibliografia para sugerir chaves de citação e renderizar a bibliografia na barra lateral. No entanto, observe que se você usar várias bibliotecas, o Zettlr usará apenas a primeira, pois não pode mesclar vários arquivos.

### `nocite`

Esta variável pode ser usada para incluir obras em sua lista de referência que não foram realmente citadas em seu documento. Coloque suas respectivas chaves de citação nesta variável. Lembre-se de colocar o valor entre aspas se ele contiver um `@` (como a maioria das citekeys faz), caso contrário, ele será interpretado como uma instrução para o Pandoc e outras variáveis no front matter podem não funcionar como esperado (por exemplo, use `nocite: '@citekey'`).

### `reference-section-title`

Use esta variável para definir um título para sua lista de referências. Isso tem o mesmo efeito de quando você termina seu documento com um título (por exemplo, `## Referências`).

::: note
Pode fazer sentido definir essa variável em um dos arquivos de exportação padrão, já que o Pandoc não adicionará esse título por padrão. Em geral, lembre-se de que todas as variáveis descritas aqui também podem ser definidas em um arquivo padrão, portanto, elas se aplicam a *todas* essas exportações.
:::

### `notes-after-punctuation`

Isso pode ser usado para direcionar o citeproc para mover notas de rodapé com suas citações após a pontuação (por exemplo, se você citar `something [@citekey].`, ele se tornará `something.[^1]` na saída).

## Adicionando variáveis a um perfil

Conforme indicado anteriormente, qualquer variável que você possa definir em um front matter também pode ser definida em um perfil. Dessa forma, as variáveis são utilizadas para qualquer documento que você exporte com esse perfil.

No entanto, por razões históricas, não é necessariamente simples fazê-lo. Especificamente, as seguintes ressalvas se aplicam:

* Algumas variáveis, como `bibliografia`, são suas próprias chaves de configuração adequadas no perfil.
* A maioria das variáveis deve ser definida sob a chave `metadata`
* Algumas variáveis podem precisar ser definidas sob uma chave diferente, `variáveis`.
