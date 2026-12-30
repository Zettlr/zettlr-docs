---
prev: ../getting-started/troubleshooting.md
---

# Primeiros Passos

Obrigado por escolher Zettlr como seu companheiro de escrita confiável. Estamos felizes em ter você a bordo. Neste documento, fornecemos a você uma ampla visão geral sobre como imaginamos o Zettlr e o orientamos em suas primeiras interações com o aplicativo. Certifique-se de também se familiarizar com os conceitos individuais mais profundamente depois, visitando as páginas de documentação que vinculamos aqui. Se você tiver alguma dúvida em algum momento que esta documentação não possa responder, não hesite em se juntar à nossa comunidade no [fórum](https://forum.zettlr.com) ou no [Discord](https://go.zettlr.com/discord) e pergunte!

## O que é Zettlr?

Vamos primeiro explicar de forma bem ampla nossa filosofia por trás do Zettlr para ajudar você a entender como imaginamos que você use o aplicativo. O Zettlr é um aplicativo maduro com quase uma década de trabalho que moldou seus recursos e design. O aplicativo é um produto apaixonado e guiado por um objetivo central: fornecer uma ferramenta que apoie decisivamente pesquisadores e profissionais de texto melhor do que qualquer outra ferramenta no mercado. Ele é desenvolvido principalmente por um grupo de pesquisadores e desenvolvedores de código aberto que se esforçam muito para validar novos recursos quanto à sua usabilidade para pesquisadores e que visam fornecer uma experiência única para a criação de textos, desde a primeira ideia até o artigo final enviado.

O Zettlr é uma ferramenta muito complexa que vem com uma série de opções e recursos de configuração, mas, ao mesmo tempo, pretendemos manter o Zettlr extremamente simples de usar. Isso significa que o caminho desde a configuração até o primeiro documento leva apenas trinta segundos. Ao mesmo tempo, quando você se tornar mais proficiente com a ferramenta, descobrirá muitos de seus recursos e poderá usar o poder do editor a seu favor. Nosso objetivo é manter todos os recursos fora do seu caminho. É perfeitamente possível usar o Zettlr como um aplicativo de anotações básico, mas com a adição de perfis de exportação personalizados e recursos de script, você pode tornar o Zettlr seu e criar fluxos de trabalho que lhe dão a capacidade de produzir novos projetos com um único clique.

Vemos o Zettlr como um projeto comunitário em que o usuário vem em primeiro lugar. Com o tempo, uma grande comunidade de pesquisadores se reuniu em torno do aplicativo, fornecendo constantemente feedback sobre o quão bem a ferramenta funciona para o núcleo de seu design: escrever e publicar artigos, artigos e até livros inteiros. Levamos a comunidade a sério e, por isso, é comum ver a equipe de desenvolvimento líder participar de discussões no Discord ou no fórum, compartilhando informações sobre por que certos recursos funcionam da maneira que funcionam e respondendo a perguntas.

Tudo isso significa que vemos o Zettlr como um investimento. Não há nenhuma corporação por trás disso, então espere que haja algumas arestas. Mas se você estiver disposto a investir tempo para aprender os detalhes do aplicativo, prometemos que você cuidará de suas necessidades. Prometemos que, à medida que você continuar aprendendo a trabalhar com eficiência com o Zettlr, receberá suporte contínuo, novos recursos e melhorias constantes.

## Sua primeira partida com Zettlr

Depois de [instalar o Zettlr](../getting-started/setup.md) e iniciar o aplicativo, ele fornecerá um guia de integração. Esta etapa guiada permite que você ajuste as configurações mais importantes muito rapidamente com apenas alguns cliques. Recomendamos fortemente que você navegue cuidadosamente por esta caixa de diálogo para garantir que, quando terminar, o Zettlr tenha a aparência e o toque que você deseja. Além disso, este guia de configuração destacará alguns recursos centrais que o aplicativo oferece a você.

![first_start_guide_1.png](../img/first_start_guide_1.png)

Você também pode optar por pular este assistente de configuração e alterar qualquer configuração posteriormente.

::: note
Não podes cometer nenhum erro aqui. Este guia de configuração simplesmente altera as configurações de preferências que você mesmo pode alterar posteriormente na caixa de diálogo de preferências, caso não esteja satisfeito com algumas de suas opções no guia de configuração.
:::

## Uma Primeira Olhada no Zettlr

Depois de concluir o assistente de configuração, uma janela principal do Zettlr será exibida. A interface está dividida em **três detalhes principais**.

* Na frente e no centro está a [**área do editor**](../editor/index.md) onde você pode ler e editar seus arquivos. Como você pode ver, o Zettlr suporta a visualização de vários documentos lado a lado em um [**split-view**](../split-view/index.md). Para demonstrar esse recurso, o aplicativo abriu um pequeno documento tutorial à esquerda e dois documentos com algumas informações úteis à direita.
* À esquerda, você pode ver o [**gerenciador de arquivos**](../file-manager/index.md) do Zettlr. O gerenciador de arquivos é onde você pode visualizar, pesquisar e gerenciar todos os seus documentos, espaços de trabalho e quaisquer arquivos adicionais dentro deles. Notavelmente, o gerenciador de arquivos é apenas uma visualização dos arquivos que já estão no seu computador. Todos os seus dados permanecem em arquivos legíveis por humanos no seu dispositivo, e não há **bloqueio de fornecedor**.
* No topo dessas duas seções, você pode encontrar a **toolbar**, uma maneira de acesso rápido a muitas das funções principais do aplicativo. A maioria dessas funcionalidades também pode ser acionada por meio de [keyboard shortcuts](../reference/keyboard-shortcuts.md), se preferir.

![user_interface_first_start.png](../img/user_interface_first_start.png)

::: tip The Sidebar
Há também uma quarta seção, [uma barra lateral](../sidebar/index.md), à direita. Não é exibido por padrão. Você pode clicar no ícone da barra lateral à direita da barra de ferramentas para fazê-lo aparecer. Esta barra lateral inclui seções para um índice, referências, arquivos relacionados e ativos relacionados a qualquer arquivo que você visualize no momento.
:::

## A Importância dos Espaços de Trabalho

Como um novo usuário, é importante entender que **Zettlr foi criado em torno da noção de [espaços de trabalho](./workspaces.md)**. Os espaços de trabalho são simplesmente pastas em algum lugar do seu computador que contém todos os seus documentos Markdown. A ideia do Zettlr é que você crie uma ou mais pastas em seu computador e coloque os documentos Markdown criados no Zettlr dentro dessas pastas. Em seguida, basta carregar essas pastas no Zettlr como áreas de trabalho.

O Zettlr também permite que você abra arquivos arbitrários, porque às vezes você recebe um arquivo de um colega, coloca-o na pasta Downloads, fornece feedback sobre ele, envia o arquivo de volta e depois o exclui novamente. Esses arquivos aparecem em uma seção detipda “Arquivos” no gerenciador de arquivos, não como um espaço de trabalho. Esses arquivos “autônomos” ou “raiz”, como os chamamos, têm menos recursos disponíveis do que os espaços de trabalho.

Assim, para aproveitar ao máximo o Zettlr, recomendamos fortemente que você designe uma ou mais pastas em algum lugar do seu computador como áreas de trabalho onde você trabalha principalmente. Para se inspirar sobre quais pastas você pode querer criar, a [próxima seção explicada as áreas de trabalho em profundidade](./workspaces.md).

::: warning
**Recomendamos fortemente** que você faça backup regularmente de seus espaços de trabalho. O método mais simples é usar um provedor de armazenamento em nuvem (como Dropbox, Google Drive, OneDrive ou iCloud) e criar os espaços de trabalho nele. Dessa forma, todos os seus arquivos serão copiados automaticamente. Além disso, você também deve fazer backup dos arquivos em um dispositivo de armazenamento externo.
:::

## Trabalhando no Tutorial

Antes de se aprofundar, recomendamos que você siga o tutorial. Primeiro, leia o arquivo intitulado “Welcome to Zettlr” e siga as instruções contidas neles. Na parte inferior, você verá um link para um segundo documento do tutorial. No total, existem três desses documentos e, ao trabalhar com eles, você pode obter alguma experiência prática com o aplicativo.

Depois de terminar de trabalhar no tutorial, volte aqui e continue lendo a documentação. Clique em “Avançar” para ir para a introdução dos espaços de trabalho.