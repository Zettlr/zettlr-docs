---
prev: ../editor/snippets.md
next: ./basic-syntax.md
---

# Sintaxe Markdown do Zettlr

Zettlr é um editor baseado em Markdown. Dessa forma, para compor seus textos no aplicativo, você não precisa gerenciar barras de ferramentas e atalhos de teclado na maior parte do tempo, mas pode criar elementos semânticos simplesmente usando caracteres de formatação enquanto digita.

Por exemplo, para criar um título, você não precisa primeiro digitar o conteúdo do texto e depois clicar em um botão para transformar o texto em um título real. Em vez disso, antes de digitar o conteúdo do título, você simplesmente cria um, dois ou mais caracteres hash (`#`), seguidos por um espaço e, em seguida, o conteúdo do título. Em muitas situações, isso será muito mais rápido, pois permite que você continue digitando sem levantar os dedos do teclado para operar o mouse ou o trackpad. É claro que o Zettlr também suporta atalhos de teclado comuns, como criar texto em negrito pressionando <kbd>Cmd/Ctrl</kbd>+<kbd>B</kbd>. Isso inserirá automaticamente os caracteres de formatação corretos para que o Zettlr saiba que este texto deve estar em negrito.

A combinação de escrever caracteres de formatação para instruir o Zettlr de que certos parágrafos devem se tornar títulos, aspas ou outros elementos que você precisará em seu texto, com atalhos de teclado inteligentes que simplificam muitas ações típicas de formatação de texto, pode tornar seu processo de escrita mais rápido do que em outros aplicativos baseados em Rich-Text. No entanto, requer uma nova forma de memória muscular.

Neste conjunto de páginas, apresentamos a você como escrever Markdown com Zettlr. Começamos com uma breve visão geral sobre o que é Markdown, antes de apresentar vários elementos sintáticos que você tem à disposição para compor artigos de pesquisa ou livros inteiros. Algumas partes desta sintaxe podem já ser familiares para você, enquanto outras não.

## Uma breve história do Markdown

Markdown é uma linguagem de escrita de texto e ideia de Aaron Swartz e John Gruber, que a criaram no início dos anos 2000 com o objetivo inicial de permitir a escrita de e-mails melhores. O problema que eles enfrentaram foi que os e-mails HTML compostos com Rich-Text são muito fáceis de ler, mas apenas alguns programas de e-mail realmente suportavam isso. Em vez disso, a maioria simplesmente exibia texto simples. O objetivo deles era criar uma convenção de como escrever e-mails de tal forma que um programa de e-mail que suportasse HTML pudesse exibir o conteúdo do e-mail usando HTML, mas que o mesmo e-mail permanecesse legível se o programa de e-mail suportasse apenas texto simples.

Hoje em dia, quase nenhum programa de e-mail entende Markdown. Em vez disso, a linguagem foi cooptada por muitos outros campos que buscavam melhores maneiras de escrever e que achavam que Markdown era a peça que faltava no quebra-cabeça. Por exemplo, os serviços de mensagens suportam um pequeno subconjunto de Markdown — se você puder digitar `**algum texto**` e ele se transformar em texto em negrito, você sabe que seu mensageiro suporta algum Markdown. O Zettlr também faz parte desse movimento para remover o Markdown, mas aplicá-lo a outras formas de texto, pois funciona muito melhor do que outras abordagens, como editores Rich-Text.

Há uma desvantagem, no entanto. O Markdown original suporta apenas um subconjunto muito pequeno e artesanal de elementos textuais — como títulos, citações em bloco, links, imagens ou texto em negrito e itálico. Muitos programas que adotaram o Markdown, entretanto, precisavam de mais. Isso significa que muitos adicionaram mais elementos além deste conjunto básico. Hoje, há enormes quantidades de extensões para a sintaxe Markdown, permitindo que os usuários insiram notas de rodapé, alertas, citações, referências cruzadas, tabelas e até mesmo contêineres diversos.

Como isso muitas vezes era feito sem coordenação, isso levou à proliferação de *dialetos* Markdown. Todos os aplicativos suportam os elementos sintáticos básicos, mas depois disso qualquer sintaxe adicional é válida. Alguns aplicativos podem suportar tabelas, outros não. Depois, existem diferentes dialetos sobre como adicionar tabelas, desde tabelas de grade até tabelas de tubos, às vezes com sintaxe ligeiramente diferente. Zettlr é o único aplicativo que suporta citações de forma completa e nativa. Felizmente, nos últimos anos, muitos programas começaram a unir-se em torno de um padrão partilhado. Se um aplicativo exigir um elemento sintático adicional, é provável que ele adote a sintaxe de um aplicativo que já o implementa, em vez de definir sua própria sintaxe.

## Nesta seção

Neste contexto, esta secção está organizada da seguinte forma:

1. A primeira página apresenta a sintaxe básica que todos os aplicativos habilitados para Markdown entendem.
2. As seções seguintes introduzem várias extensões à sintaxe Markdown suportadas pelo Zettlr. Quando necessário e aplicável, mencionaremos quais outros aplicativos no ecossistema mais amplo também suportam essa sintaxe ou se alguns aplicativos importantes não a suportam.