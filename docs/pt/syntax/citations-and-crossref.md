# Citações e CrossRef

Dois recursos exclusivos do Zettlr são seu suporte nativo para referências acadêmicas e referências cruzadas de tabelas, figuras e equações em seus documentos.

Nesta seção, descrevemos ambos os tipos de sintaxe e explicamos como o Zettlr ajuda você a adicionar citações e referências. Começamos com citações e depois explicamos CrossRef.

> [!important]
> Tanto as citações quanto as referências cruzadas quase não são suportadas por nenhum editor ou ferramenta, exceto Pandoc e Zettlr. Portanto, espere que nenhuma outra ferramenta entenda adequadamente a sintaxe sem plug-ins ou configuração adicional.

## Citações

As citações estão no centro de todo documento acadêmico. O Zettlr oferece recursos de primeira classe para apoiar suas reivindicações com referências.

> [!tip]
> Antes que o Zettlr possa acessar suas referências, você precisará exportar sua biblioteca para um arquivo que o Zettlr possa ler. Para saber como isso funciona, [compilamos um guia abrangente sobre como fazer isso com o Zotero](../guides/reference-manager-integration.md).

### Anatomia de uma Citação

Cada citação consiste em até quatro partes, das quais apenas uma é obrigatória:

* Um **prefixo opcional** que precede a citação.
* Uma **chave de citação obrigatória** que especifica o trabalho que deve ser citado.
* Um **localizador opcional** que especifica a localização exata dentro do trabalho citado (por exemplo, um número de página ou um capítulo).
* Um **sufixo opcional** que inclui mais informações após a referência.

Estas são as mesmas quatro partes que você pode configurar no seletor Zotero com as quais você já deve estar familiarizado. Assim, vamos começar demonstrando como as configurações no seletor Zotero são transformadas em citações válidas quando você exporta uma obra:

![citation_parts.png](../img/citation_parts.png)

Neste exemplo, destacamos o **prefixo** em amarelo, a **chave de citação** real em verde, o **localizador** em roxo e o **sufixo** em azul-petróleo. Você pode identificar facilmente que a chave de citação, que se esconde atrás do rótulo “Ermakoff, 2013”, é obrigatória.

> [!note]
> **O Zettlr não usa o seletor de citações do Zotero**. Em vez disso, ele utiliza a sintaxe de citação do Pandoc. A sintaxe de citação do Pandoc é equivalente ao seletor, mas em vez de usar uma interface gráfica para modificar sua citação, você escreve todas as partes da citação diretamente.
>
> Isso pode ser muito mais rápido quando você estiver sintonizado com a sintaxe, porque você não precisa esperar o seletor abrir, clicar nos elementos e esperar que o seletor aplique suas alterações posteriormente.

A sintaxe para compor uma citação usando a sintaxe Pandoc é quase a mesma que ficará quando renderizada. O texto de exemplo acima seria escrito assim:

```markdown
Este é um texto [veja @Ermakoff2013, p. 45ff para uma discussão].
```

Como você pode ver, a sintaxe de citação reflete exatamente como as citações regulares no texto são escritas. O benefício? Zettlr e Pandoc são inteligentes o suficiente para pegar essas informações e formatá-las **independentemente do estilo de citação que você usa**!

::: tip
Embora o seletor do Zotero ofereça uma caixa de seleção para “omitir o autor” de uma obra (ou seja, exibir apenas o ano), você pode obter a mesma funcionalidade acrescentando a tecla de citação com um hífen (`-`).

Exemplo: A citação `[-@Ermakoff2013]` seria renderizada como `(2013)` sem o autor.
:::

### Tipos de Citações

Dependendo de onde você deseja referenciar uma obra, você pode escolher entre três variantes de citações:

1. `[@Author2015, p. 123]` será renderizado como `(Author 2015, 123)`
2. `@Author2015` será renderizado como `Author (2015)`
3. `@Author2015 [p. 123]` será renderizado como `Author (2015, 123)`

A **primeira opção** produzirá uma referência independente, onde prefixo, sufixo e todas as partes do trabalho referenciado estão contidos na citação. Ao usar esta opção, você mantém a maior flexibilidade e, ao exportar, ela será convertida na sintaxe correta (incluindo notas de rodapé, se você usar um estilo de citação que exija notas de rodapé).

No entanto, às vezes você pode querer incluir uma citação perfeitamente em sua frase. Por exemplo, você pode querer escrever algo assim:

```markdown
… e como Ermakoff (2013, p. 45ff) salientou…
```

Isso não funcionará com a opção um, pois colocará o sobrenome do autor entre colchetes em vez de na frente deles. Para garantir que o nome do autor seja colocado na frente dos colchetes e, portanto, faça parte da frase, coloque a citekey **sem colchetes** dentro da frase:

```markdown
… e como @Ermakoff2013 apontou …
```

Isso será renderizado imediatamente como `Ermakoff (2013)`. Se você usar um estilo de citação que exija notas de rodapé, o sobrenome do autor permanecerá como parte da frase, mas o conteúdo dos colchetes será movido para uma nota de rodapé na exportação.

Para adicionar informações adicionais à citação, como um localizador ou um sufixo, use colchetes *diretamente após a citekey*:

```markdown
… e como @Ermakoff2013 [p. 45ff] apontou …
```

Isso adicionará as informações do localizador e/ou sufixo nos colchetes atrás do sobrenome do autor (ou na nota de rodapé, dependendo do estilo).

> [!important]
> Como o Zettlr se concentra no ambiente de escrita, ele sempre pré-renderizará suas citações usando um estilo no texto. Ao exportar um artigo finalizado, você pode especificar qualquer estilo de citação suportado, incluindo estilos de citação de notas de rodapé ou até mesmo estilos numéricos comuns nas ciências da computação.

### Inserindo Citações

Desde que você tenha direcionado o Zettlr para um arquivo que contenha suas citações, você pode inseri-las facilmente com a ajuda do preenchimento automático. Comece digitando um símbolo `@` em uma posição válida. A “posição válida” significa: o `@` está no início de uma linha, precedido por espaços em branco ou diretamente após um colchete de abertura.

Nesse caso, o Zettlr sugerirá automaticamente chaves de citação da sua biblioteca para preenchimento automático. Basta começar a digitar letras da chave de citação (ou seja, do nome do autor ou do ano) para que o Zettlr remova chaves de citação não correspondentes até que a chave necessária esteja visível. Em seguida, navegue com as setas do teclado pela lista até que a entrada correta seja destacada e pressione <kbd>Enter</kbd>.

![citation_autocomplete_example.png](../img/citation_autocomplete_example.png)

O Zettlr mostra as informações bibliográficas da citekey selecionada no momento em uma dica de ferramenta adicional ao lado da entrada. Isso ajuda você a verificar se tem a entrada correta, especialmente em casos (como você pode ver na captura de tela) em que há várias publicações por ano.

Quando o preenchimento automático completar a citekey, ele usará sua sintaxe preferida para inserir a citação. Isso inclui inserir um colchete de fechamento, se necessário, ou adicionar colchetes atrás da citekey, dependendo da sua configuração.

![preferences_citations.png](../img/preferences_citations.png)

Você pode alterar a forma como o Zettlr preenche automaticamente as chaves de citação navegando na seção preferências → “Citações”. Aqui você pode escolher um dos três tipos de citações que foram introduzidos acima. Isso é útil especialmente se você costuma usar referências no texto.

> [!tip]
> Pode haver momentos em que você queira cortar e colar uma citekey diretamente do seu gerenciador de referências. Se você estiver usando o Zotero com o plugin BetterBibTeX, o plugin vem com recursos para agilizar esse processo, o que requer uma configuração única.
>
> No Zotero, vá ao menu `Configurações` e selecione `Melhor BibTeX` na barra lateral para abrir as configurações do plugin. Vá até a seção chamada `Cópia rápida` e escolha `Citação Pandoc` no menu `Formato de cópia rápida`. Em seguida, selecione `Exportar` na barra lateral `Configurações`. No menu suspenso denominado `Formato de item`, selecione a opção denominada `Melhor cópia rápida da chave de citação BibTeX`. Isso conclui a configuração necessária.
>
> No futuro, você pode selecionar um ou vários itens no Zotero e arrastá-los para o painel do editor Zettlr para inserir citações. Se preferir cortar e colar citekeys, você pode fazê-lo selecionando uma entrada no Zotero e usando o atalho <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> para copiar a citekey para a área de transferência.

Para obter mais informações sobre como usar citações de acordo com o mecanismo citeproc do Pandoc, [consulte o guia oficial](https://pandoc.org/MANUAL.html#citations).

## CrossRef

Com a compreensão da sintaxe de citação em mente, agora é hora de aprender a escrever referências cruzadas. Como mencionado acima, a sintaxe de referência cruzada é uma extensão simples da sintaxe de citação que você acabou de aprender.

> [!caution]
> Embora o Zettlr suporte a sintaxe CrossRef imediatamente, você terá que executar algumas etapas iniciais de configuração para que essa sintaxe funcione ao exportar seus arquivos. Consulte o [guia CrossRef](../editor/crossref.md) para saber como configurar o Pandoc CrossRef, que os alimenta.

### Introdução à sintaxe CrossRef

A sintaxe CrossRef é fácil de aprender quando você entende a sintaxe de citação, já que CrossRef é essencialmente uma extensão dela. Cada referência cruzada consiste em dois elementos:

1. Um ID de figura/tabela/equação que você especifica usando [atributos Pandoc](./attribute-syntax.md).
2. Uma referência que se parece quase com uma citação normal.

A principal diferença entre uma citação e uma referência cruzada é que a “citekey” de uma referência cruzada é o ID que você especificou anteriormente, e não um trabalho da sua biblioteca de referência. Além disso, referências cruzadas não oferecem suporte a localizadores ou sufixos.

### Identificadores CrossRef

Como as referências cruzadas usam a mesma sintaxe das citações regulares, elas devem seguir um formato específico para que o filtro CrossRef possa identificá-las e deixar as citações reais como estão, para que o citeproc possa lidar com elas.

Cada identificador **deve** seguir este formato:

```
{fig,tbl,eq,sec,lst}:<a-z0-9->
```

Como você pode ver, os identificadores de referência cruzada consistem em duas partes, separadas por dois pontos (`:`). A primeira parte deve ser `fig` (para figuras), `tbl` (para tabelas), `eq` (para equações), `sec` (para seções) ou `lst` (para listagens como blocos de código). A segunda parte deve ser um rótulo simples que pode incluir letras ASCII, números, pontos e hífens.

O Pandoc CrossRef usa essa convenção para identificar referências cruzadas que ele deve manipular e distingui-las de citekeys (que, por exemplo, não podem conter caracteres de dois pontos).

### Declarando elementos para referência cruzada

Para poder fazer referência cruzada a uma tabela, figura, equação, listagem ou seção, primeiro você deve atribuir a ela um ID que siga o formato acima mencionado. Você faz isso utilizando a [sintaxe do atributo Pandoc](./attribute-syntax.md):

```markdown
Primeiro, uma imagem:

![Imagem ALT](my-plot.png){#fig:plotA}

Em seguida, uma tabela (onde o ID é definido na legenda):

| Coluna | Coluna |
|--------|--------|
| Um | Dois |

: Tabela A {#tbl:tabelaA}

Por último, uma equação:

[$$\hat{y} = \beta_0 + \beta_1 x + \epsilon$$]{#eq:equação1}
```

A equação neste exemplo é encapsulada dentro de um [Pandoc span](./bracketed-spans-fenced-divs.md), que especifica o intervalo de texto ao qual esse ID deve ser aplicado. A imagem e a tabela são referenciadas implicitamente.

Para referenciar esses elementos em seu texto, você usa esses IDs como se fossem citekeys:

```markdown
Conforme mostrado em [table @tbl:tableA], podemos ver […]

Consulte [figura @fig:plotA] para obter um gráfico da análise de regressão.
```

> [!CAUTION]
> A sintaxe Crossref requer colchetes ao redor da citação, mas estes *não* serão transformados em colchetes na exportação, o que é diferente de como as citações são analisadas. Se desejar fazer referência a algo entre colchetes, escreva-o manualmente:
> 
> ```markdown
> Como mostra o gráfico abaixo ([@fig:plotA]), […]
> ```

### Prefixos CrossRef

Referências cruzadas suportam prefixos. Se você fornecer apenas o ID de referência cruzada, o CrossRef usará rótulos padrão, como `Fig.` ou `Tbl.`. Ao adicionar um prefixo na frente do ID, você pode personalizar isto:

```markdown
Conforme mostrado acima ([ver tabela @tbl.table2.2]), […].
```

Isso seria o seguinte:

```markdown
Conforme mostrado acima (ver tabela 3), […].
```

onde o conteúdo entre colchetes está vinculado à tabela real (ou outro elemento referenciado).

Você também pode referenciar várias figuras, tabelas ou outros elementos ao mesmo tempo, separando-os como citações regulares com ponto e vírgula. O CrossRef, ao exportar seu arquivo, tentará compactar todos os itens referenciados em intervalos numéricos compactos (onde, digamos, `[@fig:fig1; @fig:fig2; @fig:fig3]` se tornaria `Figs. 1-3`).

> [!TIP]
> Embora o Zettlr pré-renderize um subconjunto da sintaxe CrossRef, você sempre pode encontrar uma documentação atualizada e completa da sintaxe disponível [na documentação oficial do CrossRef](https://lierdakil.github.io/pandoc-crossref/).
