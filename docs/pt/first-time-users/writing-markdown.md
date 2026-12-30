# Escrevendo Markdown

Agora que você configurou seus espaços de trabalho e criou um arquivo, o próximo passo é simplesmente começar a escrever. Zettlr é um editor Markdown e, como tal, permite escrever usando a sintaxe Markdown. Mais especificamente, ele usa um superconjunto de vários padrões que chamamos de “Zettlr Markdown.”

Mesmo que você nunca tenha trabalhado conscientemente com Markdown, certamente já o utilizou, porque ele é onipresente. A maioria dos Chatbots e outros LLMs normalmente produzem código Markdown para formatar suas respostas. Veja o seguinte texto:

```markdown:line-numbers
# What is Markdown?

Markdown é uma **linguagem de marcação** que pode ser usada para *formatar* (mas não
estilo!) documentos de texto. Ele suporta todas as sintáticas comuns e algumas úteis
elementos incluindo [links](https://www.zettlr.com), `texto monoespaçado`,
ou elementos ainda mais complexos como blockquotes e listas:

> Esta é uma citação.

1. Item de lista Um
2. Um segundo item
3. A terceira vez é um encanto
```

Como você notará, este texto é fácil de ler – mesmo em sua forma “bruta” – e fácil de escrever. É por isso que muitos softwares que você usa todos os dias oferecem suporte a isso. Por exemplo, você pode usar Markdown em…

* … Discord
* … WhatsApp
* … muitos fóruns
* … GitHub
* … Slack
* … ChatGPT, Claude, Mistral, e outras LLMs
* … e muito mais.

Para começar rapidamente a usar a sintaxe do Markdown, recomendamos fortemente o guia de [Aprenda X em Y Minutos](https://learnxinyminutes.com/markdown/). O guia está disponível em vários idiomas e tudo o que você vê lá é compatível com Zettlr. Se você quiser se acostumar a escrever Markdown limpo e inequívoco, [veja as especificações do CommonMark](https://spec.commonmark.org/current/). Além disso, há um [livro sobre a sintaxe Markdown com sabor do GitHub](https://gitbookio.gitbooks.io/markdown/content/).  Para aqueles envolvidos na escrita acadêmica, vale a pena ler a [seção do manual Pandoc sobre seu Markdown estendido](https://pandoc.org/MANUAL.html#pandocs-markdown).

## Atalhos Comuns para Formatação de Texto

Na maioria das vezes, você não precisa digitar todos os caracteres de formatação para deixar o texto, claro, em preto. Zettlr incorpora muitos atalhos de teclado comuns para elementos, e alguns tornam o processo ainda mais simples!

Aqui está uma lista de alguns atalhos comuns e como eles funcionam no Zettlr:

| Atalho | Descrição |
|----------------------------------------------------------------|------------------------------------------|
| <kbd>Cmd/Ctrl</kbd>+<kbd>B</kbd> | Negrito |
| <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd> | Itálico |
| <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | Inserir link.                  |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> | Inserir imagem |
| <kbd>Cmd/Ctrl</kbd>+<kbd>T</kbd> | Criar lista de tarefas |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | Comentário alternativo |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>C</kbd> | Copiar com formatação |
| <kbd>Cmd/Ctrl</kbd>+<kbd>V</kbd> | Colar com formatação |
| <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> | Colar como simples |

Existem muitos outros atalhos disponíveis. Você pode encontrar tudo na [página de referência correspondente](../reference/keyboard-shortcuts.md).

> [!tip]
>Quando digitamos <kbd>Cmd/Ctrl</kbd>, queremos dizer "pressione a tecla Command se estiver usando um Mac, e a tecla Control, se estiver usando um computador Windows ou Linux".

## Mais sobre como escrever Markdown

Esta página visa apenas ajuda-lo a começar a escrever Markdown. Há um guia mais abrangente sobre a sintaxe do Markdown que o suporte do Zettlr [na seção do editor Markdown](../syntax/index.md).