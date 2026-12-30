# Extensões em linha

Nesta seção, documentamos elementos inline adicionais que o Zettlr entende. Alguns desses elementos podem não ter suporte universal, por isso adicionaremos informações sobre onde você pode esperar que esses elementos funcionem ou não.

## Destaque

O Zettlr suporta destaque de texto, que é exibido no estilo de destaque de texto usando um marcador de texto. Por padrão, tanto o Zettlr quanto quando você exporta um documento mostram isso na cor amarela. Isso pode ser personalizado com [CSS personalizado](../guides/custom-css.md) e com [modelos personalizados](../guides/journal-latex-template.md).

Para marcar um intervalo de texto, cerque-o com sinais iguais:

```markdown
Esta é uma frase ==com um intervalo destacado==.
```

Resultado:

> Esta é uma frase <span style="background-color: yellow; color: black;">com um span</span> destacado.

Para que isso funcione durante a exportação, a extensão `mark` deve estar habilitada. O Zettlr garante que esse seja o caso, a menos que você desative isso explicitamente.

> [!important]
> Esta sintaxe é suportada principalmente pelo Pandoc, o que significa que a maioria dos ambientes que usam o Pandoc (como RStudio ou Positron) devem suportá-lo. No entanto, a maioria dos analisadores online (por exemplo, no GitHub) normalmente não suportam essa sintaxe.

## Strike-Through

Outro elemento que não fazia parte do Markdown original, mas que se tornou comum, é marcante no texto:

```markdown
Esta é uma frase ~~com uma parte riscada~~ no meio.
```

Resultado:

> Esta é uma frase ~~com uma parte riscada~~ no meio.

> [!important]
> Essa sintaxe se tornou amplamente difundida. Você pode esperar que a maioria dos ambientes o suporte. No entanto, alguns ainda podem não ter apoio para isso.

## Tags

Este é um elemento inline personalizado que permite conectar notas usando tags dentro do Zettlr. Elas funcionam exatamente como as hashtags que você talvez conheça nas plataformas de mídia social:

```markdown
This is a sentence which is followed by a set of tags. #todo #explainer
```

Por padrão, essas tags serão removidas dos seus documentos durante a exportação, pois elas só fazem sentido no ambiente do Zettlr.

> [!tip]
> Você também pode colocar tags em um front matter YAML. Dessa forma, você pode adicionar tags aos seus arquivos que contenham espaços. As tags inline não permitem espaços.

> [!caution]
> Como tags e títulos podem ser difíceis de distinguir, recomendamos fortemente que você adicione um espaço entre os caracteres de formatação do título e o texto do título. Dessa forma, não há ambiguidade se a linha começa com uma etiqueta ou um título.

> [!important]
> As tags são um recurso bastante exclusivo do Zettlr e, portanto, você não deve esperar que elas sejam detectadas como tags em outros ambientes. A maioria dos analisadores irá ignorá-los e, dependendo de suas necessidades, isso pode ser perfeitamente aceitável.

## Links Wiki

Essa sintaxe é exclusiva do Zettlr há muitos anos, antes de ser adotada por mais e mais outros aplicativos. Hoje em dia, links wiki são bastante comuns, pelo menos em editores sérios do Markdown.

Os links Wiki funcionam de forma semelhante aos links Markdown normais, mas usam uma sintaxe diferente. Eles são encapsulados por dois colchetes. Além disso, é necessário um nome de arquivo. Um título é opcional e pode ser separado por um caractere de pipe (`|`). Exemplo:

```markdown
Esta é uma frase que leva a um [[concept|file.md]].
```

Os links Wiki são suportados nativamente durante as exportações e serão convertidos em links regulares. Porém, devido a algumas divergências na ordenação dos elementos, você terá que escolher um sabor. A maioria dos editores segue a ordem `[[link|title]]`, assim como o Zettlr. Mas se você pretende usar seus documentos com um analisador que espera os elementos na ordem inversa (`[[title|link]]`), você precisará informar isso ao Zettlr. Você pode fazer isso nas preferências → Zettelkasten.
