# Editor de Tabela

As tabelas Markdown tendem a ficar bastante pesadas devido aos muitos caracteres envolvidos e ao fato de que as tabelas pipe não suportam várias linhas por célula. Tomemos como exemplo o seguinte exemplo:

```markdown
| # | Nome | Descrição | Preço | Quantidade |
|--:|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|----------|
| 1 | Chave de fenda sônica | Um dispositivo para todos os fins. Ele substitui todas as suas ferramentas atuais para dar conta de uma jornada multidimensional através do espaço e do tempo.                                             | $ 99,99 | 1 |
| 2 | Rifle E-11 | Confiado pelas tropas imperiais, este rifle é a arma menos precisa, mas ainda mais usada na Galáxia.                                                                         | $ 329,95 | 2.000 |
| 3 | Toalha | Todos nós sabemos que você sempre deve levar uma toalha em qualquer viagem intergaláctica. Esta toalha multiuso é a companheira ideal caso seu planeta esteja prestes a ser exterminado. | $ 12,30 | 157 |
| 4 | Sua mãe | Você está discutindo com um filósofo? Experimente este argumento de matar tudo testado em Freud!                                                                                          | inestimável | 1 |
```

No Zettlr, ficaria assim:

![long_markdown_table.png](../img/long_markdown_table.png)

Embora cada célula da tabela esteja alinhada para se ajustar à largura total de cada coluna, é difícil trabalhar com uma tabela desse tipo.

> [!tip]
> Para saber como inserir manualmente uma tabela e a sintaxe suportada para adicionar tabelas, leia a [documentação de sintaxe de tabela](../syntax/tables.md).

## O Editor de Tabela

Para facilitar a criação de tabelas, o Zettlr vem com um editor de tabelas. O editor de tabelas detectará tabelas de tubos Markdown em seu documento e renderizará como tabelas reais que suportam quebra de linha e contêm bordas menos confusas.

Com o editor de tabelas, a tabela mencionada acima fica assim:

![Uma tabela exibida pelo editor de tabelas](../img/zettlr_table.png)

::: note
Devido à complexidade das tabelas de grau e, especialmente, à capacidade de produção de layouts muito complexos, o editor de tabelas oferece suporte apenas a tabelas de tubos.
:::

### Editando Tabelas

Para editar tabelas com o editor de tabelas, clique em qualquer uma das células da tabela e comece a escrever. A sintaxe Markdown regular é suportada.

Sempre que uma célula estiver ativa, você verá a fonte Markdown da célula. Cada célula que não estiver ativa será renderizada como HTML para tornar a exibição menos confusa.

## Navegação pelo Teclado

Ao editar uma tabela, os seguintes atalhos de teclado estão disponíveis:

- <kbd>Tab</kbd>: Move para a próxima célula. Se a última coluna estiver ativa, vá para a primeira célula da próxima linha. Se o cursor estiver na última coluna da última linha, uma nova linha será adicionada automaticamente.
- <kbd>Shift</kbd>+<kbd>Tab</kbd>: Move para a célula anterior. Se o cursor estava na primeira coluna, vá para a última célula da coluna anterior.
- <kbd>Return</kbd>: Move para a mesma coluna na próxima linha.
- <kbd>Shift</kbd>+<kbd>Enter</kbd>: Move para a mesma coluna na linha anterior.
- <kbd>&uarr;</kbd>/<kbd>&darr;</kbd>: Move para a mesma coluna na linha anterior/seguinte. Nenhuma nova linha será adicionada se você estiver na primeira ou na última linha.
- <kbd>&larr;</kbd>/<kbd>&rarr;</kbd>: Mova o cursor para a esquerda/direita. Se o cursor estiver no início/fim do conteúdo da célula, vá para a célula anterior/seguinte.

Com esses atalhos, você pode inserir conteúdo facilmente em suas tabelas usando movimentos naturais. Você primeiro deseja preencher o cabeçalho da tabela e depois adicionar um conjunto de dados por linha. Portanto, <kbd>Tab</kbd> é seu amigo aqui:

![Um explicador visual de como funciona a navegação pelo teclado](../img/zettlr_table_movement.png)

## Adicionando Linhas e Colunas

O editor de tabelas também possui um conjunto de botões na borda da tabela. Isso permite adicionar uma nova linha ou coluna no local especificado.

![Os botões de borda do editor de tabela](../img/table_with_edge_buttons.png)

Esses botões sempre aparecem na borda da célula atualmente ativa. Clique em qualquer célula da linha ou coluna à qual deseja adicionar uma nova linha ou coluna para mover esses botões para lá.

## Removendo Linhas e Colunas

Para remover uma linha ou coluna, basta clicar com o botão direito em qualquer célula da linha ou coluna que deseja remover. Em seguida, selecione o item correto do menu de contexto.

![table_editor_context_menu.png](../img/table_editor_context_menu.png)

Através deste menu de contexto, você pode adicionar ou remover linhas e colunas, trocar linhas e colunas ou limpá-las (remover seu conteúdo). Você também pode limpar ou excluir a tabela inteira.

## Atalhos de teclado

Você tem vários atalhos de teclado disponíveis que facilitam o trabalho com tabelas e permitem evitar a abertura do menu de contexto em vários casos:

> [!tip]
> Muitos desses atalhos podem ser personalizados de acordo com suas preferências.

| Atalho de teclado | Função |
|-|-|
| <kbd>Guia</kbd> | Mover para a próxima célula (<kbd>Shift</kbd> para a célula anterior) |
| <kbd>Entrar</kbd> | Mover para a próxima linha (<kbd>Shift</kbd> para a linha anterior) |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&uarr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>&uarr;</kbd>) | Adicione uma linha antes da atual |
| <kbd>Alt</kbd>+<kbd>&uarr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>&uarr;</kbd>) | Troque a linha atual pela anterior |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&darr;</kbd> <br>(macOS: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>&darr;</kbd>) | Adicione uma linha após a atual |
| <kbd>Alt</kbd>+<kbd>&darr;</kbd> <br>(macOS: <kbd>Ctrl</kbd>+<kbd>&darr;</kbd>) | Troque a linha atual pela próxima |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&rarr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>&rarr;</kbd>) | Adicione uma nova coluna à direita da atual |
| <kbd>Alt</kbd>+<kbd>&rarr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>&rarr;</kbd>) | Troque a coluna atual pela próxima |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&larr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>&larr;</kbd>) | Adicione uma nova coluna à esquerda da atual |
| <kbd>Alt</kbd>+<kbd>&larr;</kbd><br>(macOS: <kbd>Ctrl</kbd>+<kbd>&uarr;</kbd>) | Troque a coluna atual pela anterior |
| <kbd>Shift</kbd>+<kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | Exclua a coluna atual |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Backspace</kbd> | Limpa a coluna atual (ou seja, insira espaços em branco) |
| <kbd>Shift</kbd>+<kbd>Cmd/Ctrl</kbd>+<kbd>Backspace</kbd> | Limpa a linha atual (ou seja, insira espaços em branco) |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Cmd/Ctrl</kbd>+<kbd>Backspace</kbd> | Limpar a tabela inteira |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Alinha o centro da coluna atual |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> | Alinha a coluna atual à esquerda |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | Alinha a coluna atual à direita |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> | Alinha a tabela no cabeçalho de seleção principal (não à esquerda/direita/centro, mas adicione a cobertura adequada para que seja bem formatada. Solicite uma fonte monoespaçada para visuais adequados.) |

## Tabelas Complexas

Às vezes, você encontrará a necessidade de inserir tabelas mais complexas com células abrangendo várias colunas e/ou linhas. Neste caso, o editor de tabelas não está disponível.

Você pode usar tabelas de notas. Zettlr oferece suporte ao realce de sintaxe deles, mesmo que o editor de tabelas não consiga lidar com eles. Alguns atalhos de teclado ainda funcionarão, mesmo em tabelas de grau.

Se as tabelas de notas forem insuficientes, você pode inserir tabelas também em outra linguagem, como HTML ou LaTeX, dependendo de onde deseja exportar o documento.

O que você pode fazer neste caso é incluir tabelas como código-fonte LaTeX bruto ou HTML. Existem ótimas ferramentas para [transformar seu RDataset](https://tex.stackexchange.com/questions/364225/export-tables-from-r-to-latex) ou arquivo de dados STATA em LaTeX ou HTML e incluir tabelas de regressão complexas por meio de sintaxe de marcação bruta.

Para incluir esse arquivo em um projeto de pesquisa maior, você pode usar o [recurso de projeto](../file-manager/projects.md) do Zettlr.