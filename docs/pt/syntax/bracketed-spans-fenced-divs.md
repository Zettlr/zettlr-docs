# Bracketed Spans e Fenced Divs

Outro recurso exclusivo do Pandoc e do Zettlr é a capacidade de cercar intervalos de texto e blocos inteiros com contêineres personalizados. Essas extensões de sintaxe permitem que você personalize seus documentos em um grau incrível.

> [!important]
> Assim como citações e referências cruzadas, esse recurso não é suportado por muitas outras ferramentas, pelo menos não sem plugins externos ou algum esforço de configuração adicional.

## Declaração do problema

Para entender o que são spans entre colchetes e divs cercados, é crucial entender o problema que esses elementos sintáticos tentam resolver.

O Markdown como linguagem foi criado para separar a escrita do processo de composição tipográfica. A ideia básica é que você escreva seus textos primeiro e cuide de quaisquer considerações de layout somente depois que eles estiverem prontos. Portanto, ele não permite propositalmente que você microgerencie como os elementos são estilizados: suas cores, bordas e outros elementos de design.

No entanto, às vezes você deseja incluir elementos com um estilo específico ou precisa aplicar um estilo para o qual não há elemento correspondente. Você pode, por exemplo, ter notado que Markdown não inclui um elemento nativo em <span style="text-decoration: underline;">underline text</span>.

Você pode, é claro, voltar a usar elementos HTML brutos para obter a aparência desejada. Mas isso tem a desvantagem de impedir que você exporte o mesmo documento para, digamos, Word ou PDF, sem perder todos os elementos HTML.

Este é o caso para o qual o Pandoc introduziu spans entre colchetes e divs cercados. Esses são elementos inline e de bloco que permitem que você atribua estilos, identificadores e outras informações a intervalos de texto ou blocos inteiros.

> [!tip]
> Vãos entre colchetes e divs cercados só fazem sentido em conjunto com a [sintaxe do atributo] (./attribute-syntax.md), que você deve consultar também.

## Vãos entre colchetes

Os intervalos entre colchetes permitem atribuir atributos a intervalos específicos de texto. Você cria um intervalo entre colchetes circundando o texto desejado com colchetes, imediatamente seguido por um conjunto de atributos entre colchetes.

Um bom exemplo é o recurso sublinhado:

```markdown
[Este texto será sublinhado]{.underline}
```

Você só precisa usar intervalos entre colchetes se não houver nenhum elemento específico que você deseja segmentar (como uma imagem ou um link).

## Fenced Divs

Às vezes, você deseja atribuir um conjunto de atributos a um parágrafo (que não suporta atributos em si) ou até mesmo a vários blocos ao mesmo tempo. Para isso você pode usar um div cercado. Um div cercado é demarcado com uma série de dois pontos (como blocos de código cercados) e, opcionalmente, um conjunto de atributos.

Por exemplo, para centralizar um parágrafo de texto, você pode usar o seguinte:

```markdown
::: {align=center}
This text will be centered.
:::
```

Um exemplo especial é o bloco de referência que é criado automaticamente pelo citeproc quando você exporta seu documento. Por padrão, a lista de referências é anexada ao final do documento. No entanto, às vezes você pode querer incluir informações *depois* da lista de referências. Para fazer isso, você pode dizer ao citeproc para usar um contêiner específico para colocar suas referências.

Se houver um contêiner com o identificador `#refs` no seu documento, o citeproc colocará a bibliografia dentro desse contêiner, em vez de adicioná-la no final. Isso permite que você, digamos, adicione um apêndice após sua lista de referências:

```markdown
# Referências

::: {#refs}
:::

# Apêndice A

…
```
Você também pode aninhar divs cercados como qualquer outro elemento de bloco. Dessa forma, você pode, por exemplo, criar um layout de duas colunas para uma apresentação do beamer:

```markdown
::: {.columns .onlytextwidth align=center}
:::: {.largura da coluna=45%}

Coluna Esquerda

::::
:::: {.largura da coluna=45%}

Coluna direita

::::
:::
```