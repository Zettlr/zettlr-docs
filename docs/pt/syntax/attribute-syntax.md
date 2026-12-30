# Sintaxe de Atributos

À medida que seus documentos se tornam mais complexos, você se encontrará cada vez mais em uma situação em que precisará atribuir identificadores a elementos ou aplicar um estilo específico. A sintaxe de atributos do Pandoc permite que você atribua vários atributos personalizados a qualquer elemento do seu texto para personalizar seu estilo ou fazer uso de filtros especiais que ampliam ainda mais os recursos do Pandoc no tratamento de seus documentos na exportação.

> [!important]
> Essa sintaxe é específica do Pandoc e normalmente só é suportada em ferramentas que usam o Pandoc para exportar seus documentos. Zettlr é a única ferramenta que detecta e analisa adequadamente a sintaxe.

## Sintaxe Básica

A sintaxe do atributo é explicada rapidamente. Para definir um conjunto de atributos para qualquer elemento, você só precisa criar um elemento de atributo para ele e especificar os atributos que deseja atribuir.

> [!warning]
> A maioria dos atributos requer extensões específicas para estarem ativas durante a exportação. As extensões necessárias para as variações de atributos que listamos aqui são habilitadas por padrão no leitor “Markdown”. No entanto, se você usar um leitor diferente, essas extensões podem não estar habilitadas ou nem mesmo disponíveis. Verifique o [manual do Pandoc](https://pandoc.org/MANUAL.html) para saber o status de cada extensão.

Existem três tipos de atributos que você pode atribuir aos elementos:

* Um identificador usando sintaxe CSS (com um `#` inicial): `#identifier`
* Uma classe que usa sintaxe CSS (com um ` inicial.`): `.minha-classe`
* Um atributo arbitrário com um valor personalizado: `attribute="value"`

Para atribuir conjuntos de atributos, tudo o que você precisa fazer é envolver seus atributos em colchetes encaracolados e colocar o conjunto *depois * do elemento ao qual você deseja atribuí-lo.

Por exemplo, para atribuir a classe `.large` a uma imagem, você pode usar a seguinte sintaxe:

```markdown
![Descrição da imagem](image.jpg){.large}
```

O Zettlr reconhecerá que o atributo definido entre colchetes se aplica ao elemento de imagem anterior, e o Pandoc tratará os atributos corretamente quando você exportar.

Em geral, os atributos sempre se aplicam ao elemento que vem diretamente antes dele, por exemplo, um título:

```markdown
## My heading {#custom-identifier}
```

Para atribuir atributos a uma tabela, você **deve** adicionar uma legenda de tabela e atribuir os atributos à legenda:

```markdown
| Célula A | Célula B |
|--------|--------|
| Célula C | Célula D |

: Minha legenda de tabela {.compact-table}
```

## Atribuição de atributos a texto arbitrário

Os atributos devem estar sempre associados a um elemento específico. Entretanto, às vezes você não tem um elemento, mas ainda deseja atribuir um atributo a um intervalo de texto. Ou talvez você queira atribuir um conjunto de atributos a vários elementos ao mesmo tempo.

Para esses casos, você pode usar [bracketed spans and fenced divs](./bracketed-spans-fenced-divs.md) do Pandoc, que apresentaremos na próxima página.

## Atributos Especiais

Ao longo dos anos, o Pandoc ganhou uma grande variedade de atributos que têm um significado especial quando você exporta um documento. Aqui documentamos alguns deles.

> [!tip]
> Para saber sempre quais atributos têm significado especial para personalizar ainda mais seus textos, consulte o [manual Pandoc](https://pandoc.org/MANUAL.html).

### Títulos não Numerados

Se você deseja que o Pandoc numere seus títulos no índice, mas isente um ou mais títulos desta regra, você pode direcionar o Pandoc para não numerar um título específico. Você pode fazer isso com a classe personalizada `unnumbered` ou com a abreviação `-`. Os seguintes títulos, por exemplo, não seriam numerados em um índice:

```markdown
#### Este é um título não numerado {.unnumbered}

#### Este título também não é numerado. {-}
```

### Títulos Não Listados

Da mesma forma, se desejar evitar que um título específico seja incluído no índice, você pode atribuir a ele a classe `não listado`. Tanto os não numerados quanto os não listados podem estar presentes:

```markdown
#### Isto é não numerado e não listado {.unnumbered .unlisted}
```

### Atributos em Blocos de Código cercados

Você já sabe que pode criar blocos de código cercados e ativar o destaque de sintaxe fornecendo um nome de idioma após a cerca de abertura:

~~~markdown
```html
<div>Um elemento HTML</div>
```
~~~

Mas e se você precisar atribuir, digamos, um identificador para [fazer referência cruzada a este bloco de código](./citations-and-crossref.md)? Nesse caso, você substituiria o nome do idioma por um conjunto de atributos e incluiria o nome do idioma como uma *classe*:

~~~markdown
```{.html #lst:my-code}
<div>Um elemento HTML</div>
```
~~~

### Números de Linha em Blocos de código

Para habilitar números de linha em blocos de código, use a classe especial `.numberLines`. Além disso, você pode definir a linha inicial usando `startFrom="100"`.

~~~markdown
```{.html #lst:my-code .numberLines startFrom="100"}
<div>Um elemento HTML</div>
```
~~~

### Sublinhando o Texto

Um elemento embutido para o qual Markdown não possui elemento é o texto sublinhado. Você pode sublinhar um elemento adicionando a classe `.underline`:

```markdown
[Este texto será sublinhado]{.underline}
```

### Especificando Tamanhos de Imagem

Outro conjunto de atributos especiais é `largura` e `altura` para imagens, que permitem modificar o tamanho de uma imagem:

```markdown
![Minha imagem](image.png){largura=75% altura=25%}
```

### Colunas de Beamer

Ao criar uma apresentação usando Markdown com a intenção de exportá-la como uma apresentação Beamer, você pode obter layouts de várias colunas usando uma combinação de [divs cercadas] (./bracketed-spans-fenced-divs.md) e um conjunto de classes especiais.

* Você cria um layout de coluna com a classe `.columns`
* Cada coluna deve ser sua própria div e ter a classe `.column`
* Você pode alinhar colunas verticalmente com o atributo `align=center`
* Para restringir a largura total de todas as colunas, use o atributo `totalwidth=80%`
* Para restringir a largura de uma coluna individual, use `width="80%"`
* Use a classe especial `.onlytextwidth` para fazer com que um contêiner de colunas abranja toda a largura do texto.

> [!tip]
> Existem muitas outras classes especiais, tanto para o projetor quanto para outros elementos. Para uma lista completa e atualizada, consulte o [manual Pandoc](https://pandoc.org/MANUAL.html).

