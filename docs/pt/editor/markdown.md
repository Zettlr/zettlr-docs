---
prev: ./index.md
---

# Introdução ao Markdown

Esta seção é uma continuação do [guia do usuário iniciante](../first-time-users/writing-markdown.md). Ele contém uma introdução mais abrangente à Sintaxe Markdown e introduz elementos especiais que o Zettlr suporta.

> [!tip]
> Mesmo esta seção contém apenas os elementos de sintaxe mais importantes para você começar. Você pode encontrar a documentação completa e integral de todos os elementos que você pode usar em nossa [seção dedicada](../syntax/index.md).

## Elementos Básicos

| Formatação         | Sintaxe                       | Saída                                |
|--------------------|-------------------------------|---------------------------------------|
| Itálico            | `_Itálico_` or `*Itálico*`    | _Itálico_                             |
| Negrito            | `__Negrito__` or `**Negrito**`| **Negrito**                           |
| Tachado            | `~~Texto~~` | <span style="text-decoration: line-through;">Texto</span> |
| Link               | `[Texto](www.example.com)`    | [Texto](#)                            |
| Imagem             | `![Descrição](image.jpg)`     | ![Descrição](../img/logo_small.png)   |
| Título             | `# Título`                    | **Título**                            |
| Título 2           | `## Título 2`                 | **Título 2**                          |
| Título 3           | `### Título 3`                | **Título 3**                          |
| Título 4           | `#### Título 4`               | **Título 4**                          |
| Título 5           | `##### Título 5`              | **Título 5**                          |
| Título 6           | `###### Título 6`             | **Título 6**                          |
| Lista com Marcadores| `* List item` (ou `+` ou `-`)| &bullet; List item                    |
| Lista Numerada     | `1. List item` (ou `1)`)      | 1. List item                          |
| Nota de Rodapé     | `Algum texto[^1].`            | Algum texto&sup1;.                    |
| Referência de Nota de Rodapé | `[^1]: Texto de Rodapé.`| &sup1; Texto de Rodapé´w.          |
| Comentário         | `<!-- Commented out -->`      | (Não vísivel)                         |
| Matemática Embutida| `$E = mc^2$`                  | $E = mc^2$                            |
| Bloco de matemática| `$$\nE = mc^2\n$`             | $E = mc^2$                            |
| Linha Horizontal   | `***` or `---`                | <hr>                                  |
| Citação            | `> Alguma citação`            | &nbsp;&nbsp;&nbsp;&nbsp;*Alguma citação*|

Esta lista não é exaustiva. O Zettlr suporta muitos outros elementos, que são introduzidos [em sua própria seção](../syntax/index.md).

## Atalhos de teclado

O Zettlr oferece uma infinidade de atalhos de teclado que tornam a escrita em Markdown ainda mais eficiente, pois evitarão que você tenha que escrever caracteres de formatação por completo.

Você pode pensar nos atalhos de teclado do Zettlr como sendo divididos em dois grupos lógicos. O primeiro grupo contém **atalhos comuns** que a maioria dos outros aplicativos também incorpora — ele segue convenções como usar <kbd>Cmd/Ctrl</kbd>+<kbd>B</kbd> para deixar o texto em negrito. O segundo grupo, entretanto, vem de **escrever código** — permite que você mova seu texto e mova seu texto com muito mais eficiência do que a maioria dos processadores de texto.

> [!note]
> Nesta documentação, você verá frequentemente a "chave" <kbd>Cmd/Ctrl</kbd>. Com isso queremos dizer que você precisará pressionar a tecla Command no macOS e a tecla Control caso contrário.

* <kbd>Cmd/Ctrl</kbd>+<kbd>B</kbd>: Tornar o texto **negrito**
* <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd>: _Enfatizar_ texto
* <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd>: Crie um novo link. O texto selecionado (se houver) se tornará o texto do link. Se houver uma URL na área de transferência, o Zettlr a usará automaticamente como destino do link.
* <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd>: Inserir uma imagem. O texto selecionado (se houver) se tornará o título da imagem. Se houver uma URL na área de transferência, o Zettlr a usará automaticamente como fonte da imagem.
* <kbd>Tab</kbd>: Recue qualquer lista um nível. Se não houver lista, insira um caractere de guia. (Se você estiver usando um leitor de tela e precisar usar o teclado para se movimentar pelo aplicativo, pressione <kbd>Esc</kbd> antes de pressionar <kbd>Tab</kbd> para desfocar o editor.)
* <kbd>Shift</kbd>+<kbd>Tab</kbd>: Desrecuo de uma lista em um nível.
* <kbd>Cmd/Ctrl</kbd>+<kbd>C</kbd>: Copiar texto como simples
* <kbd>Cmd/Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>C</kbd>: Copiar texto com formatação (por exemplo, para colar texto formatado no Microsoft Word)
* <kbd>Cmd/Ctrl</kbd>+<kbd>X</kbd>: Cortar texto. Se não houver seleção, este comando corta a linha inteira.
* <kbd>Cmd/Ctrl</kbd>+<kbd>V</kbd>: Colar texto (se você copiou o texto formatado, isso o converterá em Markdown antes da inserção)
* <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>: Colar texto como simples
* <kbd>Cmd/Ctrl</kbd>+<kbd>Z</kbd>: Desfazer
* <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd>: Refazer
* <kbd>Alt</kbd>+<kbd>&uarr;</kbd>: Troque a linha atual pela anterior
* <kbd>Alt</kbd>+<kbd>&darr;</kbd>: Troque a linha atual pela próxima
* <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&uarr;</kbd>: Copie a linha atual acima
* <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>&darr;</kbd>: Copie a linha atual acima
* <kbd>Alt</kbd>+<kbd>L</kbd> (<kbd>Ctrl</kbd>+<kbd>L</kbd> no macOS): Selecione a linha atual
* <kbd>Cmd/Ctrl</kbd>+<kbd>F</kbd>: Abra o painel de pesquisa
* <kbd>Cmd/Ctrl</kbd>+<kbd>G</kbd>: Próxima ocorrência
* <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>: Ocorrência anterior
* <kbd>Cmd/Ctrl</kbd>+<kbd>D</kbd>: Selecione a próxima ocorrência

::: note
O Zettlr também oferece dois modos avançados de escrita: Emacs e Vim. Sempre que você ativar um desses modos, eles alterarão muitas combinações de teclas e oferecerão novas. Essas configurações são recomendadas apenas para usuários avançados.
:::

## Edição multicursor

Para economizar tempo durante o processo de edição, você pode usar a edição com vários cursores para fazer alterações simultâneas no seu documento. Em seguida, as teclas digitadas se aplicam simultaneamente a todos os cursores ativos ou áreas selecionadas.

Para adicionar cursores, mantenha pressionadas as teclas <kbd>Cmd</kbd> (macOS) ou <kbd>Ctrl</kbd> (Windows/Linux) enquanto clica dentro do texto.

Para criar várias seleções a partir dos cursores, mantenha pressionada adicionalmente <kbd>Shift</kbd> e qualquer uma das teclas de seta.

## Dialeto Markdown do Zettlr

Infelizmente, não existe “uma” especificação Markdown que defina todos os elementos que você possa precisar. Historicamente, diferentes empresas e produtos de software adotaram o Markdown em vários momentos da história e implementaram elementos personalizados sempre que necessário.

Isso levou à formação de vários chamados “dialetos” de Markdown. Por exemplo, há [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax),, há [CommonMark](https://spec.commonmark.org/current/) (uma tentativa de padronizar a sintaxe) e há [Pandoc Markdown](https://pandoc.org/MANUAL.html#pandocs-markdown).

O Zettlr suporta quase todos os elementos do dialeto mais abrangente e abrangente: Zettlr Markdown. Em comparação com outros dialetos, o dialeto Zettlr inclui suporte imediato para muitos elementos que os acadêmicos precisam, incluindo, mas não se limitando a:

* Tabelas complexas
* Figuras
* Notas de rodapé
* Citações e referências cruzadas
* … e mais

> [!warning]
> Embora os dialetos Markdown sejam, em sua maioria, compatíveis entre si, nem sempre é esse o caso. Alguns dialetos podem, por exemplo, não suportar sintaxe de citação ou usar uma maneira ligeiramente diferente de criar tabelas. Se você quiser escrever Markdown para um sistema específico, certifique-se sempre de verificar quais elementos esse sistema suporta.

## Elementos especiais no Zettlr Markdown

O Zettlr suporta muitos elementos especiais, alguns dos quais nenhuma outra ferramenta suporta. Todos eles são introduzidos na [seção sobre Zettlr Markdown](../syntax/index.md). Aqui está uma breve introdução:

* Destaque de texto
* Sublinhado de texto
* Blocos e equações matemáticas
* Diagramas de sereia
* Notas de rodapé
* Tabelas
* Citações
* Referências cruzadas
* Advertências (também conhecidas como chamadas ou alertas)
* Sintaxe de atributos
* Vãos entre colchetes e divisões cercadas
* Hashtags
* Links Wiki
* … e mais.