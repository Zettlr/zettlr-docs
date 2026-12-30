# Configurações

Neste documento de referência, descrevemos as várias preferências que o Zettlr possui.

## Navegando na janela de opções

A janela de seleção agrupa todas as configurações disponíveis por categorias e “cartões” de configurações.

Você pode navegar pela janela de duas maneiras. Você pode clicar nas categorias da lista à esquerda e percorrer todas as configurações que fazem parte desta categoria. Ou você pode inserir um termo de pesquisa na barra de pesquisa para filtrar todas as configurações com base no conteúdo do texto.

A seguir, descrevemos cada configuração com base em suas categorias.

::: note
As configurações podem ter nomes diferentes no seu idioma.
:::

## Em Geral

Configurações gerais relacionadas ao aplicativo.

![preferences_general.png](../img/preferences_general.png)

**Idioma do Aplicativo**

Define o idioma usado para todo o aplicativo. Solicite uma reinicialização.

**Salvamento Automático**

Determine se você precisa salvar os arquivos manualmente usando <kbd>Cmd/Ctrl</kbd>+<kbd>S</kbd> ou se o Zettlr salvar automaticamente os arquivos de forma agressiva (“imediatamente”) ou com um pequeno atraso. Este último necessitará de menos recursos.

**Pasta de Imagens Padrão**

Especifique um caminho relativo ou absoluto que será considerado a pasta de imagens padrão. O padrão, “ativos” significa que o Zettlr salvará as imagens em uma pasta “ativos” relativa ao arquivo Markdown em questão.

**Comportamento**

Define algumas configurações comportamentais gerais para o aplicativo. “Sempre carregar alterações remotas” significa que o Zettlr recarregará automaticamente quaisquer alterações externas em documentos atualmente abertos em seus editores. Se desligado, você precisa confirmar se as alterações serão recarregadas. A configuração “evitar abrir arquivos em novas orientações” substituirá o documento atualmente aberto quando você abrir outro.

**Atualizações**

Controle se o Zettlr verifica automaticamente novas atualizações. *Desative esta configuração se você instalou o Zettlr por meio de um gerenciador de pacotes. O gerenciador de pacotes poderá atualizar o Zettlr para você.*

## Aparência

Controle o comportamento visual do Zettlr.

![preferences_appearance.png](../img/preferences_appearance.png)

**Modo Escuro**

Controla se o aplicativo será usado em um tema escuro ou claro. Use uma configuração de programação para determinar se o Zettlr alterna automaticamente entre os modos claro e escuro. “Seguir sistema operacional” significa que o Zettlr alternará entre os modos claro e escuro assim como seu sistema operacional o fará. Você também pode agendar manualmente com a configuração “Ligado”. Determine o horário em que o modo escuro deve ser ativado (relógio de 24 horas) e quando deve retornar ao modo claro (também relógio de 24 horas).

**Tema**

Determina o tema do editor. Estas são configurações selecionadas que determinam a família da fonte, o tamanho e algumas opções de núcleos no editor.

**Opções da Barra de Ferramentas**

Permite ativar ou desativar os botões da barra de ferramentas conforme necessário. Alguns botões da barra de ferramentas são obrigatórios e não podem ser desativados aqui.

**Barra de Status**

Determina se o Zettlr mostrará uma barra de status para documentos.

**CSS Personalizado**

Fornece um atalho para abrir um guia CSS personalizado do gerenciador de ativos.

## Gerenciador de arquivos

Controle o comportamento do gerenciador de arquivos.

![preferences_file_manager.png](../img/preferences_file_manager.png)

**Modo de Exibição**

Selecione o modo de exibição do gerenciador de arquivos. “Thin” mostra apenas uma árvore de pastas ou uma lista de arquivos. “Expandido” mostra uma árvore de pastas e uma lista de arquivos. “Combinado” mostra pastas e arquivos intercalados em uma árvore de diretórios.

**Mostrar Informações do Arquivo**

Mostra metadados na lista de arquivos, se ativos.

**Mostrar Pastas acima dos Arquivos**

Determina se as pastas são descrições acima dos arquivos no gerenciador de arquivos. Se desativado, as pastas serão exibidas intercaladas com seus arquivos, opções de acordo com suas configurações.

**Exibição do Nome do Documento Markdown**

Determine como o Zettlr exibe seus documentos Markdown no gerenciador de arquivos. “Somente nome do arquivo” significa que sempre usaremos simplesmente o nome do arquivo. Se esta opção estiver selecionada, você também pode determinar se o Zettlr deve mostrar as extensões dos arquivos ou ocultá-las. “Título, se aplicável” usa a propriedade `title` do assunto YAML, se disponível; caso contrário, use o nome do arquivo. “Primeiro título nível 1, se aplicável” usa o primeiro título nível 1 como nome do arquivo, se disponível; caso contrário, use o nome do arquivo. “Título ou primeiro título nível 1, se aplicável” usa a propriedade `title`, se disponível, então o primeiro nível de título 1, e somente se nenhum estiver disponível, ele volta para o nome do arquivo.

**Exibição de Hora**

Para indicar quando um arquivo foi modificado ou criado pela última vez, selecione a opção desejada aqui. Isso afeta tanto a exibição no gerenciador de arquivos quanto o carimbo de dados/hora usado para classificar os arquivos com base na hora.

**Classificando**

Ao classificar o conteúdo da pasta por nome, selecione se deseja usar uma ordem ASCII simples ou uma ordem mais natural que leve em consideração grupos lógicos.

## Editor

Controle o comportamento do editor.

![preferences_editor.png](../img/preferences_editor.png)

**Modo de entrada**

Escolha entre normal, Vim e Emacs. O Emacs define diferentes atalhos de teclado para navegar em seus documentos. O Vim oferece uma experiência de edição completamente diferente. Recomendamos “Normal” para a maioria dos usuários.

**Renderização de Markdown**

Determina como o Markdown será renderizado. “Preview” significa que o Zettlr mostrará uma experiência de rich text, “raw” significa que o Zettlr mostrará uma sintaxe do Markdown. Quando “Visualizar” é selecionado, você pode ajustar quais elementos devem ser renderizados.

**Formatando Caracteres para Negrito e Itálico**

Markdown permite formato negro e itálico com sublinhados ou asteriscos. Esta configuração seleciona quais caracteres o Zettlr usa quando você usa atalhos de teclado para deixar o texto em negrito ou itálico.

**Verifique Markdown para Problemas de Estilo**

Se ativado, o Zettlr executará um linter informando se seus documentos Markdown estão formatados corretamente.

**Editor de Tabela**

Ative para renderizar tabelas Markdown usando elementos de tabela reais. Essa configuração também é controlada pelo modo de renderização (as tabelas não serão renderizadas se você alternar para “raw”).

**Modo sem Distrações**

Controla como funciona o modo sem distrações. Você pode silenciar linhas não focadas e ocultar a barra de ferramentas no modo sem distrações.

**Contador de Palavras**

Determina se os contadores de palavras mostram palavras ou caracteres. Internamente, o Zettlr sempre contará ambos. Além disso, a barra de status sempre mostrará ambos.

**Modo de Legibilidade**

Selecione o algoritmo a ser usado ao usar o modo de legibilidade.

**Tamanho da Imagem**

Use isso para restringir as imagens a um tamanho máximo dentro do editor, independentemente do tamanho real da imagem.

**Tamanho da Fonte**

Define o tamanho da fonte do editor.

**Tamanho do recuo**

Determine quantos espaços o Zettlr irá inserir quando você recuar usando <kbd>Tab</kbd>. Você também pode inserir guias.

**Mostrar barra de ferramentas de formatação quando o texto for selecionado**

Exibe uma pequena barra de ferramentas com algumas ferramentas de formatação comuns ao lado do texto selecionado. Semelhante ao Microsoft Word.

**Mostrar números de linha para arquivos Markdown**

Quando ativado, o Zettlr também mostrará números de linha em arquivos Markdown. Zettlr sempre mostra números de linha para arquivos de código.

**Destacar espaço em branco**

Marque para que o Zettlr destaque os espaços em branco em seus documentos.

**Sugerir emojis durante o preenchimento automático**

Ative para incluir emojis ao preencher automaticamente usando o caractere de dois pontos.

**Mostrar Prévia de Links**

Se estiver ativado, o Zettlr entrará em contato com o servidor por trás de um link para exibir uma visualização detalhada do link. Desligue para evitar que o Zettlr entre em contato com os sites antes de visitar o link.

**Fechar automaticamente pares de caracteres correspondentes**

Se ativado, caracteres como colchetes serão inseridos automaticamente em pares. Pode tornar a escrita de links ou outros elementos sintáticos mais rapidamente.

## Verificação Ortográfica

Ajuste a verificação ortográfica e outras ferramentas de idioma.

![preferences_spellchecking.png](../img/preferences_spellchecking.png)

**LanguageTool**

Controle a integração do LanguageTool. Se ativado, o Zettlr executará seu texto por meio do LanguageTool para fornecer feedback gramatical e ortográfico rico.

**Rigor**

Escolhe entre um modo “Padrão” básico e um modo “Exigente” mais rigoroso. Controle quantas sugestões o LanguageTool fornece.

**Língua Materna**

Selecione seu próprio idioma nativo. Ajuda o LanguageTool a verificar possíveis falácias, como “falsos amigos”.

**Variantes Preferidas**

Ajuda o LanguageTool para determinar qual idioma você provavelmente quis dizer ao digitar um deles.

**Provedor de LanguageTool**

Selecione um provedor para o LanguageTool. Você pode escolher seus servidores oficiais ou selecionar um servidor personalizado aqui.

**LanguageTool Premium**

Se você assinar o LanguageTool, insira seu nome de usuário e chave de API aqui para obter mais comentários sobre seu texto. Observe que o Zettlr irá ignorar seu servidor personalizado se você inserir algo aqui. Deixe esses campos em branco para usar um servidor personalizado.

**LanguageTool: Regras Ignoradas**

Mostra uma lista de todas as regras que você desativou no editor. Clique no botão para reativar a regra.

**Correção Ortográfica**

Permite selecionar dicionários compatíveis com Hunspell para verificações ortográficas simples.

**Dicionário do Usuário**

Contém todos os termos que você adicionou ao dicionário do usuário. Clique no botão para removê-los.

## Autocorreção

Controle suas configurações de autocorreção e Magic Quotes.

![preferences_autocorrect.png](../img/preferences_autocorrect.png)

**Correção Automática**

É ativado, executa correções automáticas e ativa aspas mágicas.

**Citações inteligentes**

Controla quais aspas tipográficas que o Zettlr insere conforme você digita.

**Padrões de Substituição de Texto**

Controla quais sequências de caracteres o Zettlr substituirá por quais. Você pode adicionar novos padrões com os campos de texto na parte inferior da tabela.

**Combine palavras inteiras**

Se estiver ativo, o Zettlr nunca substituirá partes de palavras.

## Citações

Controlar as configurações relacionadas às solicitações

![preferences_citations.png](../img/preferences_citations.png)

**Preenchimento Automático de Citações**

Controla como o Zettlr preencha automaticamente as chaves de citação quando você aceitar uma sugestão. Isso fará com que o Zettlr adicione a estrutura em torno das restrições para que você precise.

**Banco de Dados de Citações**

Selecione um arquivo CSL JSON, BibTeX ou BibLaTeX para que o Zettlr possa oferecer citações e informar ao Pandoc como formatar suas remessas durante a exportação.

**Estilo CSL**

Forneça um estilo CSL em [zotero.org/styles](https://www.zotero.org/styles) para personalizar como suas especificações serão formatadas. Aplique-se apenas durante as exportações.

## Zettelkasten

Controle a funcionalidade relacionada ao PKMS do Zettlr.

![preferences_zettelkasten.png](../img/preferences_zettelkasten.png)

**IDs de Zettelkasten**

Diz ao Zettlr como ele deve gerar IDs para seus arquivos. Além disso, forneça ao Zettlr uma expressão regular que ele pode usar para identificar seus IDs.

**Links Internos**

Controla como o Zettlr é necessário automaticamente quando você cria um link interno. Quando “Sempre usar o título do arquivo como rótulo para links internos” estiver ativo, o Zettlr inserirá o nome do arquivo ou ID como destino do link, bem como o título do arquivo como rótulo do link. Se desligado, o Zettl fornecerá apenas o destino do link. “Usar o ID do arquivo como destino do link” controla se o Zettlr sempre usará apenas nomes de arquivo para vincular arquivos ou se usará o ID do arquivo, se disponível.

**Formato do Link**

Controla como os links do seu sistema funcionam. A maioria dos sistemas permite os links primeiro, mas alguns sistemas são desativados para que o título do link seja instalado primeiro. Se você precisar interagir com esse sistema, altere esta configuração de acordo.

**Inicie uma pesquisa de texto completo ao seguir links internos**

Se estiver ativo, o Zettlr não apenas seguirá um link se você clicar com <kbd>Cmd/Ctrl</kbd>, mas também procurará o conteúdo deste link na pesquisa global.

**Crie automaticamente arquivos inexistentes nesta pasta ao seguir links internos**

Especifica uma pasta na qual o Zettlr criará arquivos que ainda não existem quando você clicar em um link para um arquivo inexistente. A pasta deve ser transmitida no Zettlr.

## Trechos

Fornecemos apenas um atalho para abrir o guia de snippets do gerenciador de ativos.

![preferences_snippets.png](../img/preferences_snippets.png)

## Importação e Exportação

Controle o comportamento do mecanismo de importação/exportação.

![preferences_import_export.png](../img/preferences_import_export.png)

**Importar e Exportar Perfis**

Contém atalhos para as guias de importação e exportação do gerenciador de ativos.

**Use o Pandoc Interno do Zettlr para Exportações**

Se você desabilitar esta configuração, o Zettlr usará o Pandoc instalado separadamente em seu computador para exportações.

**Abra automaticamente arquivos exportados com sucesso**

Se ativado, o Zettlr abre automaticamente os arquivos após a exportação. Não se aplica a exportações de projetos.

**Aplicar extensão de destaque na exportação**

Controla se os destaques serão reconhecidos (`==mark==`) na exportação. Ativará à força a extensão `mark` durante as exportações, independentemente das configurações no perfil.

**Remover tags de arquivos ao exportar**

Controla o Lua Filter de remoção de etiquetas. Quando marcado, o filtro removerá todas as tags encontradas. Se desativado, deixa as tags como estão.

**Links Internos**

Controla o comportamento do filtro Lua do link. “Remover completamente” significa que ele atuará como o filtro de tags e removerá totalmente os links. “Desvincular” significa que substituirá os links apenas pelo destino do link. “Não toque” significa que o filtro não modificará seus links de alguma forma.

**Pasta de destino para arquivos exportados**

: Controlará para onde o Zettlr exportará seus arquivos. “Pasta temporária” significa que eles serão removidos pelo seu computador se você não usar os arquivos. “Igual ao local do arquivo” significa colocar o arquivo exportado na mesma pasta do arquivo de origem. “Ask” exibirá uma caixa de diálogo de seleção de massas na exportação.

**Comandos de exportação personalizados**

Permite especificar comandos personalizados para contornar o próprio mecanismo de exportação do Zettlr.

## Avançado

Controle diversas configurações avançadas.

![preferências_advanced.png](../img/preferences_advanced.png)

**Padrão para novos nomes de arquivos**

Determina como o Zettlr calcula novos nomes de arquivos.

**Não solicite nome de arquivo ao criar novos arquivos**

Por padrão, você tem a oportunidade de escolher um nome de arquivo diferente. Selecione esta opção para que o Zettlr crie o arquivo imediatamente.

**Use a aparência nativa da janela**

Disponível apenas no Linux. Se selecionado, o Zettlr usará as decorações de janela padrão de sua distribuição. Se desativado, o Zettlr renderizará seu próprio cromo da janela.

**Ativar vibração da janela**

Torna o plano de fundo das janelas no macOS bastante transparente.

**Mostrar aplicativo na área de notificação**

Se ativado, exibe um ícone do Zettlr na barra de menu (no macOS) ou na área da bandeja (no Windows e Linux).

**Comportamento de Zoom**

O que acontece quando você pressiona <kbd>Cmd/Ctrl</kbd>+<kbd>+</kbd> e <kbd>Cmd/Ctrol</kbd>+<kbd>-</kbd>.

**Tratamento de Arquivos**

Controle onde o Zettlr exibe quais tipos de arquivos e como ele será aberto quando você clicar neles. “Exibir no gerenciador de arquivos” faz com que esses arquivos se aplicam no gerenciador de arquivos. “Exibir na barra lateral” mostra esses arquivos na barra lateral. “Abrir com” determina se o Zettlr abrirá os arquivos internamente ou permitirá que seu computador abra com o aplicativo padrão do sistema.

**Extensões de Nome de Arquivo Personalizadas**

Este controle permite que você especifique extensões de nome de arquivo adicionais e arbitrárias para que os arquivos sejam exibidos. Esses arquivos serão exibidos apenas na barra lateral.

**Lista de permissões de renderização de iframe**

Por padrão, o Zettlr perguntará antes de carregar qualquer iframe por motivos de segurança. Este controle lista todos os domínios que o Zettlr não solicitará antes de carregar imediatamente o iframe. Isso deve incluir apenas domínios confiáveis. Remova tudo para segurança máxima.

**Pesquisa de vigilância**

Obsoleto.

**Excluindo itens**

Principalmente relevante para distribuições Linux onde a funcionalidade “lixo” é opcional. Se nenhuma pasta de lixo for especificada, a exclusão de arquivos falhará. Habilite esta configuração para excluir os itens de forma irreversível nesse caso.

**Modo de Depuração**

Ativa o modo de depuração. Fornece um novo menu de aplicativo (“Desenvolver”) e mostra “Inspecionar elemento” nos menus de contexto.

**Versões Beta**

Oferece a instalação de versões beta, se marcada. Só funciona se você ativar as verificações de atualização.