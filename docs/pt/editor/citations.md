# Citações

Uma característica central do Zettlr é sua estreita integração com citações. O Zettlr integra-se diretamente com seu gerenciador de referências favorito. Os gerenciadores de referência suportados incluem, por exemplo, Zotero, JabRef, Juris-M e arquivos de biblioteca BibTeX ou BibLaTeX simples.

> [!tip]
> Documentamos todos os recursos da sintaxe de citação na [seção de documentação correspondente](../syntax/citations-and-crossref.md).

## Integração com gerenciadores de referência

Antes que o Zettlr possa acessar suas referências, você precisará exportar sua biblioteca para um arquivo que o Zettlr possa ler. Para saber como isso funciona, [compilamos um guia completo sobre como fazer isso com Zotero](../guides/reference-manager-integration.md).

::: tip
Se você já estiver usando bibliotecas de referência BibTeX ou BibLaTeX, não precisará fazer nada além de carregar o arquivo no Zettlr. Se você usa Zotero, EndNote ou um gerenciador de referências que não funciona diretamente com arquivos, você precisará exportá-lo primeiro.
:::

## Habilitando Citações

Depois de ter um arquivo com sua biblioteca em mãos, você pode ativar conforme desejar. Fazer isso é tão simples quanto apontar o Zettlr para o arquivo de sua biblioteca.

Para isso, abra as preferências do Zettlr, navegue até “Citações” e localize o arquivo de sua biblioteca.

![preferences_citations.png](../img/preferences_citations.png)

::: tip
Se você precisar usar arquivos de biblioteca por arquivo, em vez de globalmente, poderá especificar o arquivo com a palavra-chave `bibliography` no frontmatter YAML. Incluímos instruções [mais abaixo nesta página](#using-a-file-specific-library).
:::

### Habilitar a configuração “Renderizar Citações"

De agora em diante, o Zettlr preencherá automaticamente qualquer citação que você digitar. No entanto, para garantir que as instruções também sejam pré-renderizadas dentro do seu editor, comprove-se que o Zettlr renderiza as especificações para começar. Para isso, você precisa estar no modo de renderização "Prévia", e ter o renderizador “citações” ativo. Para saber mais, consulte [o guia sobre a aparência do editor](./appearance.md#preview-and-raw-modes).

## Bibliografia

Como você cita, o Zettlr gerará automaticamente uma bibliografia de visualização na [Barra lateral](../sidebar/index.md). Você pode abrir a barra lateral com o botão mais à direita da barra de ferramentas e navegar até a aba de bibliografia. Esta bibliografia será automaticamente anexada ao seu documento quando você exportá-la.

::: note
Apenas com citações no texto, a bibliografia será renderizada com um estilo simples na barra lateral. Sempre que você exportar seu arquivo, a bibliografia também será formatada corretamente usando o estilo de citação de sua escolha.
:::

## Usando uma biblioteca específica de arquivos

Às vezes, você pode querer adicionar algumas chaves de citação por arquivo. Para fazer isso, você deve adicionar o arquivo bibliográfico ao [YAML frontmatter](../syntax/yaml-frontmatter.md) do seu arquivo. Se o Zettlr detectar a propriedade `bibliografia` no front matter de um arquivo, ele carregará automaticamente esse arquivo e oferecerá itens desse arquivo em vez de sua biblioteca principal.

Exemplo:

```yaml
---
title: "Meu documento"
tags: tag1, tag2, tag3
bibliography: ./assets/references.json
---
```

::: note
Observe que, embora você possa adicionar vários arquivos de biblioteca a essa propriedade, o Zettlr só pode manipular um e, portanto, selecionará apenas o primeiro arquivo de bibliografia.
:::

## Alterando o estilo de citação

Internamente, o Zettlr sempre usará o estilo Chicago para renderizar citações. Portanto, suas citações visualizadas sempre estarão “no texto” e nunca no estilo de nota de rodapé. Isto é para ser uma conveniência e para confirmar que tudo está funcionando.

Mas é claro que você pode usar diferentes estilos de citação, dependendo dos requisitos do diário para o qual está escrevendo ou de suas preferências pessoais. Para alterar o estilo de citação, você precisa baixar o arquivo CSL correspondente. Um ótimo ponto de partida é o [repositório de estilo Zotero](https://www.zotero.org/styles).. Lá você pode pesquisar estilos de citação específicos, visualizá-los e baixá-los. Outra boa opção é o [repositório de estilos Citation Style Language](https://github.com/citation-style-language/styles)

Você pode apontar o Zettlr para um arquivo CSL de três maneiras. Primeiro nas preferências gerais. Na aba `Exportar`, abaixo do campo do seu arquivo de banco de dados de citações, você pode selecionar seu estilo CSL preferido. Isto será utilizado para todas as exportações.

Em segundo lugar, você pode definir um estilo CSL específico para um projeto específico. Com a pasta do seu projeto visível no gerenciador de arquivos, clique com o botão direito do mouse na pasta do projeto e selecione “Propriedades” → “Configurações do projeto….” Na aba “Arquivos” você pode especificar o arquivo CSL a ser usado ao exportar seu projeto.

Terceiro, você pode especificar um estilo CSL apenas para um arquivo específico, fornecendo-o no front matter YAML do arquivo. Por exemplo:

```yaml
csl: ./styles/acta-philosophica.csl
```

## Customizando a Lista de Referências

Por padrão, o Pandoc simplesmente anexará uma lista de referências ao final dos seus documentos, sem nenhuma decoração. Isto normalmente não é desejável, especialmente porque as listas de referência devem ter pelo menos um título.

### Adicionando um cabeçalho de seção

A maneira mais fácil de adicionar um cabeçalho de seção à sua lista de referências é anexar um título chamado “Referências,” “Bibliografia,” ou semelhante ao final do seu documento. Embora isso possa parecer um pouco estranho ao visualizar o documento no Zettlr, isso garantirá que a bibliografia tenha um título apropriado sobre exportação. Como o Pandoc simplesmente anexará a bibliografia renderizada ao seu documento, este título “solitário” se tornará o título da sua lista de referências na exportação.

No entanto, isso pode rapidamente se tornar complicado à medida que você cria cada vez mais arquivos. Seria ótimo se você pudesse automatizar esse processo. Felizmente, você pode fazer isso.

Em vez de especificar a seção de título todas as vezes, você pode fornecer um nome padrão para cada perfil de exportação. Para fazer isso, vá para o [Assets Manager](../export/assets-manager.md), por exemplo, pressionando <kbd>Cmd/Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>,</kbd>. Na guia “Exportar”, selecione o perfil para o qual deseja fornecer uma seção de referência padrão e adicione o seguinte código:

```yaml
metadata:
  reference-section-title: "“Referências”"
```

Personalize “Referências” ao seu gosto (por exemplo, “Bibliografia” ou uma tradução dela). Se o perfil já tiver a propriedade `metadata`, coloque `reference-section-title` lá em vez de duplicar a propriedade. Garanta o recuo adequado.

### Personalizando o `reference-section-title` por arquivo

Especificar `reference-section-title` em um perfil de exportação aplicará esse título a todos os arquivos. Mas e se você quiser que certos arquivos tenham um cabeçalho de seção diferente? O Pandoc também permite que você forneça esse rótulo usando [YAML frontmatter](../syntax/yaml-frontmatter.md). Para fazer isso, basta colocar `reference-section-title` em sua própria linha (não recuada) dentro do front matter YAML de um arquivo.

::: warning
O perfil de exportação substitui o título da seção de referência do frontmatter. Isso significa que, se você especificar `reference-section-title: Bibliography` no seu frontmatter, mas tiver colocado `reference-section-title: References` na propriedade `metadata` do seu perfil de exportação, o Pandoc usará o último, e não o primeiro. É por isso que os perfis integrados do Zettlr não vêm com um padrão para `reference-section-title` integrado. Para alguns casos de uso, pode ser mais fácil deixar de fora o `reference-section-title` do perfil de exportação e especificá-lo manualmente para cada arquivo. Você também pode usar [Snippets](./snippets.md) para fornecer modelos para vários tipos de relatórios que vêm com o `reference-section-title` correto.
:::

### Especificando a localização da lista de referências

Por padrão, o Pandoc anexará a seção de referência renderizada ao seu documento, o que em quase todos os casos é suficiente. Entretanto, em algumas circunstâncias raras, isso não é o ideal. Por exemplo, imagine que você está escrevendo um relatório com alguns apêndices. Normalmente, você deseja que a lista de referências apareça após o corpo principal do relatório, mas antes de qualquer um dos apêndices.

Para fazer isso, você pode informar explicitamente ao Pandoc onde colocar a lista de referências. Você faz isso criando um contêiner com o ID `#refs`. O Pandoc reconhece isso e colocará a bibliografia neste contêiner, em vez de apenas anexar a lista. Por exemplo:

```markdown
## Conclusão

Algumas reflexões finais...

## Referências

::: {#refs}
:::

## Apêndice A

Algumas informações do apêndice...
```

O Pandoc substituirá a construção do suporte encaracolado de três pontos pela sua lista de referências.

::: warning
Se você especificar explicitamente a localização de suas referências colocando um `#refs`-container, o Pandoc ignorará seu `reference-section-title`. Neste caso, você deve especificar o título manualmente (conforme mostrado no exemplo).
:::

::: tip
Isso também implica que você pode fornecer a lista de referências várias vezes. O Pandoc colocará a lista de referências em qualquer contêiner com o ID `#refs`. Você pode ler mais sobre como colocar a bibliografia no [Manual Pandoc](https://pandoc.org/MANUAL.html#placement-of-the-bibliography).
:::

### Formatando a Lista de Referências

A maior parte da formatação da lista de referências será derivada do estilo de citação específico que você usa. Esses estilos de citação especificarão, por exemplo, se a lista de referências deve usar um recuo suspenso, quanto as entradas devem ser espaçadas e muito mais. No entanto, muitas vezes, essas regras de formatação fornecidas são muito espaçosas e, às vezes, você precisa tornar o layout da seção de referência mais rígido. Para fazer isso, você efetivamente tem duas rotas comuns disponíveis.

A primeira é substituir o estilo básico da lista. Você faz isso fornecendo certos atributos ao contêiner `#refs` (o que significa que para formatar a lista de referências, você terá que especificar explicitamente a localização da lista de referências). Isso é apenas escassamente documentado pelo Pandoc, e o suporte é um tanto fraco, mas você pode fornecer os seguintes atributos:

```md
:::{#refs .hanging-indent entry-spacing="0" line-spacing="2"}
:::
```
A classe `hanging-indent` habilitará à força um recuo suspenso, mesmo para estilos de citação que não o prescrevem. Ele é adicionado automaticamente quando o estilo de citação exige.

Os atributos `espaçamento entre entradas` e `espaçamento entre linhas` determinam, respectivamente, quanto espaço deve haver entre entradas individuais e linhas. Eles são fornecidos em pontos percentuais, onde `1` é igual a 100%. Portanto, um espaçamento de entrada de `0` garantirá que as entradas individuais sejam consecutivas, enquanto um espaçamento de entrada de `2` significará que há duas linhas de distância entre cada entrada.

::: note
O suporte para essas regras de formatação não é totalmente claro. Alguns estilos de citação e alguns perfis de exportação parecem ser imunes à alteração do espaçamento entre linhas. Use-os com cautela. Para controlar melhor a formatação, continue lendo.
:::

A segunda rota para ajustar a formatação da lista de referências é substituir diretamente os estilos. Isso lhe dá mais controle sobre a lista de referências, mas dependendo de como você faz isso, você pode se restringir a apenas um único alvo de exportação. Por exemplo, para alterar a forma como as referências são exibidas em HTML, você precisará usar CSS. Para alterar a forma como eles são exibidos em arquivos PDF, você precisará usar diretivas LaTeX (ou diretivas Typst ou tectônicas, dependendo do mecanismo utilizado).

Ao usar CSS, você pode direcionar algumas classes CSS:

* `.references`, `.csl-bib-body`: Essas classes são aplicadas ao contêiner circundante de cada lista de referências.
* `.hanging-indent`: Esta classe também é anexada ao contêiner, se o estilo CSL exigir ou se você a especificar explicitamente.
* `.csl-entry`: Esta classe é aplicada a uma entrada individual e permite que você altere as propriedades das entradas individuais.

***

LaTeX, on the other hand, uses lengths to determine the overall measurements of the exported PDF. These lengths are normally set globally, but they can be changed for different parts of document. One of these lengths is `parindent`, which controls the hanging indent of all paragraphs.

Whenever you use the command `\setlength` LaTeX will overwrite the specified length from wherever it encounters this command until you use `\setlength` again. Since the references section is formatted using paragraphs like the rest of the document, they will be formatted in this default style. To re-format the list of references, you should overwrite these just before the list of references.

```latex
\setlength{\parindent}{-1cm} % Recuo suspenso negativo
\setlength{\leftskip}{0,5 cm} % Recuo geral
\setlength{\parskip}{0.1cm} % Espaçamento entre parágrafos
```

O exemplo acima renderizaria a lista de referência com um recuo negativo de menos um centímetro. Além disso, ele aplicará um recuo geral de meio centímetro em relação às margens da página. Por exemplo, se a margem esquerda da sua página estiver definida como três centímetros, os parágrafos da lista de referências serão deslocados 3,5 centímetros. O último valor (`parskip`) controla o espaçamento _entre_ parágrafos, portanto haverá um intervalo de dez milímetros entre os parágrafos.

O exemplo acima é um bom lugar para começar. Você pode procurar mais comprimentos para ajustá-los e ajustá-los ao seu gosto.

::: tip
Se você estiver enviando, por exemplo, para um periódico STEM que fornece seu próprio modelo LaTeX, você pode usar esse modelo diretamente para exportar seu arquivo, garantindo que tudo já funcione conforme o esperado.
:::

## Acessando o PDF de uma referência do Zettlr

De tempos em tempos, você relê algo que escreveu e deseja verificar novamente uma obra referenciada. Você pode fazer isso simplesmente clicando com o botão direito em uma citação e abrindo o arquivo PDF correspondente.

![citações_contexto_menu.png](../img/citações_contexto_menu.png)

Quando você trabalha com BibLaTeX ou BibTeX, os caminhos para os arquivos PDF precisam ser incorporados ao arquivo. Ao exportar CSL JSON do Zotero, esses caminhos não serão incorporados ao arquivo. Se você usa um banco de dados JSON CSL, o Zotero precisa ser executado em segundo plano para que o Zettlr possa consultar o Zotero para obter o caminho correto do PDF e abri-lo para você.