# Tabelas

Outro elemento que o Zettlr suporta são as tabelas. As tabelas se originam no dialeto Markdown “com sabor do GitHub”, mas foram amplamente aprimoradas pelo Pandoc e outros.

> [!important]
> Embora as tabelas de pipe sejam amplamente suportadas e devam ser identificadas corretamente por muitos outros editores e ferramentas, o mesmo não pode ser dito das tabelas de grade. Em geral, as tabelas são difíceis de manusear e, como tal, não são necessariamente tão difundidas como se gostaria. O melhor suporte de tabela é fornecido pelo Pandoc, o que significa que as exportações do Zettlr devem sempre funcionar melhor.

## Introdução às Tabelas

As tabelas no Markdown podem ser escritas em um dos dois estilos: existem tabelas **grid** e existem tabelas **pipe**. Esses nomes referem-se ao formato da sintaxe da tabela.

Uma tabela de grade é assim:

```markdown
+----------+----------+
| Cell A:A | Cell A:B |
+==========+==========+
| Cell B:A | Cell B:B |
+----------+----------+
```

Resultado:

| Cell A:A | Cell A:B |
|----------|----------|
| Cell B:A | Cell B:B |

A mesma tabela pode ser produzida com caracteres de tubo:

```markdown
| Cell A:A | Cell A:B |
|----------|----------|
| Cell B:A | Cell B:B |
```

Resultado:

| Cell A:A | Cell A:B |
|----------|----------|
| Cell B:A | Cell B:B |

::: tip
A referência de sintaxe completa para tabelas de grade pode ser encontrada no [manual Pandoc](https://pandoc.org/MANUAL.html#extension-grid_tables). A sintaxe para tabelas de tubos está localizada [aqui](https://pandoc.org/MANUAL.html#extension-pipe_tables).
:::

Especifique o alinhamento das colunas da tabela com dois pontos (`:`). Um único cólon esquerdo (ou nenhum) especifica o alinhamento esquerdo padrão, enquanto um cólon direito especifica o alinhamento direito. Dois dois pontos especificam o alinhamento centralizado:

```markdown
| Quantidade | Descrição | Preço |
|:-------|:-----------:|------:|
| 3 | Carottes | $ 1 |
| 1 | Aipo | $ 0,50 |
| 1 | Pão | $ 4,69 |
```

Resultado:

| Quantidade | Descrição | Preço |
|:-------|:-----------:|------:|
| 3 | Carottes | $ 1 |
| 1 | Aipo | $ 0,50 |
| 1 | Pão | $ 4,69 |

Não importa como você alinha o conteúdo da tabela em seus documentos, desde que os dois pontos sejam colocados adequadamente. A tabela será exportada usando o alinhamento correto posteriormente. Além disso, o [editor de tabelas](../editor/tables.md) pré-renderizará corretamente suas tabelas.

## Legendas da tabela

O Zettlr suporta legendas de tabelas que descrevem seu conteúdo. Você faz isso criando um novo bloco diretamente abaixo da tabela que o descreve:

```markdown
| Quantidade | Descrição | Preço |
|:-------|:-----------:|------:|
| 3 | Carottes | $ 1 |
| 1 | Aipo | $ 0,50 |
| 1 | Pão | $ 4,69 |

: Esta tabela lista os itens juntamente com sua quantidade e preço.
```

Embora o Zettlr não pré-renderize as legendas da tabela de uma maneira especial, elas serão transformadas corretamente quando você exportar o documento.

## Inserindo Tabelas

Como criar a estrutura básica de uma tabela pode ser complicado, o Zettlr inclui um recurso que pode gerar a sintaxe correta. Para inserir uma tabela no seu documento, clique no botão da barra de ferramentas correspondente que se parece com uma tabela.

Será aberto um pop-up que mostra uma grade. Ao mover o mouse sobre a grade, as células superiores esquerdas desta grade serão destacadas. Mova o cursor do mouse até que a quantidade correta de colunas e linhas seja destacada e clique. O Zettlr então inserirá o andaime básico para uma mesa de tubos desse tamanho.

## Atalhos de Teclado

Para ajudar ainda mais no trabalho com tabelas, todos os atalhos suportados no [editor de tabelas](../editor/tables.md) também são suportados ao trabalhar com tabelas Markdown brutas.

Além disso, mesmo que o editor de tabelas não consiga visualizar tabelas de grade, vários comandos funcionam corretamente em tabelas de grade.