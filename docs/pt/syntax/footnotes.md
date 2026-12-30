# Notas de Rodapé

As notas de rodapé são uma parte crucial de qualquer fluxo de trabalho de redação sério. O Zettlr utiliza a sintaxe do Pandoc para habilitar o suporte a notas de rodapé. Além disso, o Zettlr oferece alguns recursos de conveniência para facilitar o trabalho com notas de rodapé.

> [!important]
> As notas de rodapé são outro elemento que proliferou em todo o ecossistema. Há até discussões para incluir isso no dialeto básico do Markdown, o CommonMark. Isso ainda não aconteceu, mas quase todos os analisadores devem entender as notas de rodapé. O que menos pessoas entendem são notas de rodapé *inline*, então tome cuidado com isso.

## Anatomia de uma Nota de Rodapé

As notas de rodapé consistem em dois elementos: um **rótulo de nota de rodapé** embutido que você coloca na posição onde deseja fazer referência a algo e uma **referência de nota de rodapé** do tipo bloco que geralmente é colocada no final de um documento e que pode conter elementos embutidos, citações ou outros elementos de bloco.

Existe uma sintaxe variante menos comum que permite definir **notas de rodapé em linha** que combinam o rótulo e a referência em um único elemento em linha.

### Notas de Rodapé Numeradas

O caso mais comum são as notas de rodapé numeradas regularmente. Para adicionar tal nota de rodapé, você precisa criar dois elementos, primeiro um rótulo de nota de rodapé e, em seguida, o conteúdo da nota de rodapé, chamado de *referência*:

```markdown
Esta é uma frase à qual estou adicionando uma nota de rodapé.[^1]
Esta é outra frase.

[^1]: Esta é a referência da nota de rodapé.
```

É comum colocar o conteúdo da nota de rodapé no final do seu documento. No entanto, você pode colocá-lo em qualquer lugar do documento, embora isso não seja recomendado e possa se tornar confuso.

> [!tip]
> O número é chamado de *identificador* da nota de rodapé.

A referência da nota de rodapé é um elemento **bloco**, o que significa que pode conter outros elementos de bloco. Para fazer isso, você precisa recuar todos os parágrafos seguintes com **quatro** espaços:

```markdown
Esta é uma frase à qual estou adicionando uma nota de rodapé.[^1]
Esta é outra frase.

[^1]: Este é o conteúdo da nota de rodapé.

    * Este é um item de lista dentro da nota de rodapé.
```

A primeira linha não recuada após a referência da nota de rodapé termina a nota de rodapé e continua o texto normal (ou inicia a próxima referência da nota de rodapé).

### Identificadores Personalizados

Você não é obrigado a usar números para criar notas de rodapé. Você pode usar texto arbitrário como identificador. O aspecto importante de uma nota de rodapé é que tanto o rótulo quanto a referência devem compartilhar **o mesmo identificador**. O identificador é qualquer coisa que siga o caractere `^` no rótulo ou referência, então `1` seria um identificador numérico comum, mas qualquer texto arbitrário também pode ser usado como identificador.

A seguir está uma nota de rodapé perfeitamente válida:

```markdown
Esta é uma frase à qual estou acrescentando
uma nota de rodapé.[^nota de exemplo] Esta é outra
frase.

[^nota de exemplo]: Este é o conteúdo da nota de rodapé.
```

> [!tip]
> A sintaxe da nota de rodapé é fortemente inspirada na sintaxe de links no estilo de referência. O único fator distintivo entre uma nota de rodapé e um link de estilo de referência é que o identificador de uma nota de rodapé **deve** começar com um circunflexo (`^`), enquanto um link **não pode**.

Para algumas pessoas, usar identificadores personalizados pode ser mais fácil, pois permite fornecer um breve resumo do que a nota de rodapé realmente diz. Sempre que você exportar um documento com notas de rodapé usando esses identificadores personalizados, esses identificadores **serão substituídos por números regulares e ascendentes**, para que você não precise se preocupar com a numeração correta das notas de rodapé.

### Notas de Rodapé em Linha

Por último, às vezes pode ser útil mover apenas uma pequena quantidade de informações para uma nota de rodapé, mas manter tudo em um só lugar. Você pode usar uma **nota de rodapé em linha** para essa finalidade. A sintaxe dessas notas de rodapé é um pouco diferente, pois move o circunflexo na frente do colchete inicial e substitui o identificador pelo texto real da nota de rodapé:

```markdown
Este é um texto apoiado por uma nota de rodapé embutida.^[Este texto aparecerá na nota de rodapé.]
```

### Vários Rótulos

Por último, você pode consultar a mesma referência de nota de rodapé várias vezes. A nota de rodapé *referência* será duplicada para cada nota de rodapé *rótulo* encontrada no texto:

```markdown
Esta é uma frase seguida de uma nota de rodapé.[^x]
Esta próxima frase é seguida pela mesma nota de rodapé.[^x]

[^x]: Este texto de nota de rodapé aparecerá duas vezes, uma vez
      para uma nota de rodapé "1" e para uma nota de rodapé "2".
```

## Notas de Rodapé e Projetos

Há uma ressalva importante em relação às notas de rodapé nos projetos. Ao usar o [recurso do projeto](../file-manager/projects.md), você pode exportar vários arquivos para um único arquivo exportado. Dentro de cada arquivo, você pode ter notas de rodapé começando com o rótulo `1` e contando para cima.

Entretanto, quando você exporta vários arquivos que contêm o mesmo identificador de nota de rodapé, **as últimas referências de nota de rodapé substituirão as anteriores**. Isso significa que o conteúdo da nota de rodapé do seu primeiro arquivo será substituído pelo conteúdo da referência com o mesmo identificador do segundo arquivo.

Para evitar isso, você precisa informar ao Pandoc que ele deve tratar cada arquivo individualmente, usando a configuração `file-scope: true`. Recomendamos que você adicione este sinalizador a cada [perfil de exportação](../export/defaults-files.md) que você usa para exportar projetos.

Quando `file-scope` estiver definido, o Pandoc primeiro transformará todos os identificadores de notas de rodapé em strings exclusivas para que não haja colisões entre os arquivos. Somente quando isso for feito, o Pandoc combinará os arquivos para criar o único arquivo de exportação.

> [!important]
> O motivo pelo qual o Zettlr não aplica essa configuração automaticamente é que `file-scope` altera todos os identificadores em um arquivo. Isso pode interromper posicionamentos de seções de referência personalizadas ou filtros que esperam IDs específicos. Portanto, embora você obtenha identificadores exclusivos de notas de rodapé, poderá perder outros recursos.

## Inserindo Notas de Rodapé

Como você está trabalhando com Markdown, você pode simplesmente escrever a sintaxe para primeiro definir a nota de rodapé e, posteriormente, fornecer o texto de referência da nota de rodapé.

No entanto, isso pode rapidamente se tornar complicado, especialmente se você estiver em um campo que vive de notas de rodapé. Portanto, o primeiro recurso de qualidade de vida fornecido pelo Zettlr é uma maneira automatizada de inserir notas de rodapé.

Para inserir uma nota de rodapé, basta pressionar <kbd>Cmd</kbd>+<kbd>Alt</kbd>+<kbd>R</kbd> (macOS) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd> (Windows/Linux).

Isso direcionará o Zettlr a criar uma nota de rodapé na posição atual do cursor e, ao mesmo tempo, inserir uma referência correspondente na parte inferior do documento atual. Ao mesmo tempo, ele colocará o cursor no início da referência da nota de rodapé para que você possa começar a escrever imediatamente o corpo da nota de rodapé. Por fim, ele renumerará automaticamente todos os identificadores de notas de rodapé para que sejam numerados em ordem crescente.

## Visualizando e navegando nas notas de rodapé

O principal objetivo das notas de rodapé é mover algum texto explicativo ou tangentes para fora do texto corrente. No entanto, isso exige alguns recursos para visualizar o texto da nota de rodapé de forma rápida e eficiente e navegar entre o rótulo da nota de rodapé e sua referência.

Passar o cursor sobre um rótulo de nota de rodapé mostrará uma dica de ferramenta que contém o texto de referência da nota de rodapé, já pré-renderizado em HTML. Isso permite que você leia o texto da nota de rodapé sem rolar.

![nota de rodapé_hover_example.png](../img/footnote_hover_example.png)

Para editar um texto de nota de rodapé, você pode clicar no botão editar dentro desta dica de ferramenta ou pode segurar <kbd>Cmd</kbd> ou <kbd>Ctrl</kbd> enquanto clica na nota de rodapé. Ambas as ações rolarão até a referência da nota de rodapé e a focarão para que você possa editar o conteúdo da nota de rodapé.

Para voltar ao rótulo da nota de rodapé no texto, clique no botão de seta ao lado da referência da nota de rodapé.

![footnote_edit_example.png](../img/footnote_edit_example.png)

## Removendo notas de rodapé

Para remover uma nota de rodapé, você terá que excluir o rótulo e a referência da nota de rodapé. Quando você pressiona <kbd>Backspace</kbd> com o cursor ao lado de um rótulo de nota de rodapé, o Zettlr primeiro selecionará o rótulo da nota de rodapé e, no segundo pressionamento, excluirá o rótulo inteiro. Em seguida, você pode excluir a referência manualmente.

Se isso criar uma falha na numeração das suas notas de rodapé, lembre-se de que as notas de rodapé serão numeradas corretamente na exportação. Quando você adiciona uma nova nota de rodapé, o Zettlr numerará novamente as notas de rodapé corretamente.