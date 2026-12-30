# Referências cruzadas

Com citações regulares, você pode referenciar outras obras em seu texto. No entanto, é comum também fazer referência a figuras e tabelas dentro de seus textos. Normalmente, as figuras demonstram visualmente os resultados, e as tabelas permitem que os leitores obtenham informações sobre sua análise de dados e verifiquem se seus resultados são sólidos. Trabalhos mais técnicos frequentemente contêm equações importantes. Mas para contextualizar esses elementos, é necessário referenciá-los em seu texto, muitas vezes por números simples. Tomemos como exemplo este trecho:

> […] Em seguida, inspecionei manualmente os principais discursos sobre esses tópicos para verificar se o tópico realmente contém conversas sobre política econômica. Veja a tabela 2 para uma lista dos tópicos econômicos do modelo principal […].

Como você pode ver, este trecho faz referência a uma tabela com o número 2. Embora referências estáticas que você literalmente digita possam ser boas, isso se torna difícil de manejar à medida que o tamanho do seu texto aumenta e, com ele, a quantidade de figuras e tabelas no seu documento. À medida que você trabalha em seu documento, você pode inserir novas figuras e tabelas ou remover as desatualizadas. Sempre que isso acontecer, você terá que atualizar todas as referências para usar a nova numeração. Dependendo da frequência com que você faz referência a tabelas, figuras ou equações no texto, isso aumenta as chances de você esquecer de atualizar uma referência em algum lugar e, de repente, você está fazendo referência a uma tabela 4 que não existe mais, quando na verdade você queria fazer referência à tabela 2.

## Apresentando CrossRef

Este é o problema que o CrossRef resolve. [CrossRef](https://lierdakil.github.io/pandoc-crossref/) é uma extensão de sintaxe para o Zettlr Markdown que permite que você faça referência a tabelas, figuras ou equações, com um número de ID exclusivo que permanece estático enquanto você escreve e que será automaticamente substituído por um número crescente de 1 até a quantidade de tabelas, figuras ou equações assim que você exportar seu documento.

> [!tip]
> Para aprender a escrever referências cruzadas no Zettlr, [leia a documentação de sintaxe](../syntax/citations-and-crossref.md#introduction-to-crossref-syntax).

O sistema consiste em uma sintaxe especial suportada pelo Zettlr e um filtro Pandoc que precisa ser instalado separadamente. Nas seções a seguir, nos concentraremos em como você pode ativar o filtro CrossRef Pandoc para garantir que a sintaxe seja substituída adequadamente na exportação. Para uma introdução à sintaxe, consulte sua [página de documentação](../syntax/citations-and-crossref.md#introduction-to-crossref-syntax).

::: warning Disclaimer
A sintaxe CrossRef não é mantida pela equipe Zettlr. Embora o Zettlr se esforce para cobrir totalmente a sintaxe, sempre há a chance de que o Zettlr não reconheça partes da sintaxe. Nesses casos, por favor, informe-nos sobre um problema. O importante é que você **sempre siga a [sintaxe oficial do CrossRef](https://lierdakil.github.io/pandoc-crossref/)**, e não o que o Zettlr exibe, porque somente a sintaxe oficial será transformada corretamente quando você exportar seus artigos para o formato de destino.
:::

## Pré-renderização Zettlr de elementos CrossRef

O Zettlr ajuda você a fazer referências cruzadas de elementos de duas maneiras. Primeiro, ele suporta nativamente a [sintaxe do span do Pandoc](../syntax/bracketed-spans-fenced-divs.md), que permite verificar se o span do atributo Pandoc que você precisa usar para criar um ID de elemento está correto, verificando se ele é renderizado como tal. Em segundo lugar, ele pode detectar a sintaxe do CrossRef e pré-renderizar o CrossRef adequadamente para ajudar você a entender o que está referenciando.

A pré-renderização CrossRef está vinculada à pré-renderização de citações (já que ambos os recursos usam quase a mesma sintaxe), portanto, sempre que o pré-renderizador de citações estiver ativado, referências cruzadas também serão exibidas. O analisador de citações identificará corretamente as referências cruzadas graças à sintaxe idêntica, portanto, mesmo quando o pré-renderizador de citações estiver desativado, você poderá verificar se suas referências cruzadas foram detectadas verificando se elas são exibidas de acordo.

> [!TIP]
> Como o Zettlr não pode vincular elementos definidos em outros arquivos (por exemplo, quando você faz referência reversa a uma tabela da seção de fundo em sua conclusão e usa dividir os capítulos em vários arquivos), recomendamos que você use IDs legíveis por humanos para suas tabelas e figuras. Por exemplo, em vez de usar o ID `#tbl:table_1.2`, recomendamos que você o nomeie, digamos, `#tbl:descriptives_main_model`. Não importa se você está usando o Zettlr ou qualquer outro programa, esta é uma boa prática.

## Habilitando CrossRef durante exportações

Assim como citações regulares e outras partes de sintaxe especializada, o Zettlr é capaz de pré-renderização, mas durante a exportação, o próprio Pandoc precisa dar suporte à sintaxe também, para que ela não seja considerada como está durante a exportação e não transformada em quaisquer elementos que você realmente desejar. Embora muitas das extensões de sintaxe do Zettlr sejam baseadas em extensões simples que você pode habilitar ou desabilitar em seus perfis de exportação, o Pandoc CrossRef é diferente.

Para habilitar a sintaxe CrossRef, você precisará baixar e instalar o filtro correspondente e habilitá-lo durante as exportações. No momento em que esta documentação foi escrita (setembro de 2026), o Zettlr não era fornecido com o filtro.

Para instalar o filtro CrossRef, siga as [instruções de configuração no repositório](https://github.com/lierdakil/pandoc-crossref#installation).. Tome cuidado para que as versões do CrossRef e do Pandoc precisem se alinhar, caso contrário, podem surgir problemas, especialmente se o Pandoc tiver alterado o layout interno do documento.

> [!TIP]
> Devido à relação sensível entre as versões CrossRef e Pandoc, recomendamos não usar o Pandoc interno e, em vez disso, instalar a versão mais recente separadamente no seu computador e instalar o CrossRef usando o mesmo método. Esta é uma maneira muito mais previsível de garantir que Pandoc e CrossRef tenham o mesmo número de versão, pois normalmente serão atualizados quase ao mesmo tempo nos repositórios.

Depois de instalar o CrossRef com sucesso, você precisa habilitá-lo durante as exportações, adicionando-o à lista de filtros ativos e também garantir que ele seja executado *antes* do citeproc. Dessa forma, o CrossRef pode reconhecer sua sintaxe e transformar seus próprios elementos de "citação" antes que o citeproc tenha a chance de reclamar sobre a falta de citekeys:

```yaml
filters:
- pandoc-crossref
- type: citeproc
```

> [!WARNING]
> O Zettlr habilita automaticamente o citeproc durante as exportações quando ele ainda não está explicitamente especificado na lista de filtros. No entanto, o Zettlr sempre acrescentará o filtro citeproc à lista de filtros. Portanto, não adicione simplesmente `pandoc-crossref` à lista de filtros, pois isso significaria que o citeproc seria executado antes do CrossRef, convertendo referências cruzadas e tornando o filtro nulo. Especifique sempre o citeproc explicitamente na lista de filtros.

