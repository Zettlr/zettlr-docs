# Uma Nota sobre Segurança

O formato Markdown é em geral uma forma muito segura de escrever. Ao contrário dos documentos Word, que só podem ser abertos com segurança em modo restrito, os documentos Markdown podem ser visualizados com muito menos cautela.

No entanto, mesmo os documentos Markdown podem ter certas implicações de segurança. Esses documentos podem conter código malicioso que pode colocar sua segurança em risco. Além disso, modelos ou outros recursos que você baixa da internet podem conter código malicioso ou até mesmo baixar vírus e malware para o seu computador.

Existem também os aplicativos que usamos para visualizar esses documentos. Mesmo que o formato do documento em si seja seguro, o mesmo pode não ser verdade para o aplicativo. Pode haver problemas de segurança pequenos ou maiores que, quando usados por atores maliciosos, podem ser transformados em vetores de ataque que colocam seus dados ou seu computador em risco.

Nesta página, descrevemos as várias maneiras pelas quais trabalhar com o Zettlr pode expô-lo a possíveis problemas de segurança se você não tomar cuidado. Se você seguir as orientações gerais de segurança deste documento e estiver vigilante, estará sempre do lado seguro.

> [!info]
> O Zettlr é constantemente examinado por pesquisadores de segurança que auditam o aplicativo em busca de maneiras pelas quais agentes mal-intencionados podem executar código onde você não esperaria. Se recebermos uma notificação de um problema tão crítico para a segurança, corrigiremos o problema o mais rápido possível e informaremos você em nossos canais de mídia social. Certifique-se de seguir o Zettlr em [Mastodon](https://fosstodon.org/@zettlr) ou [Bluesky](https://bsky.app/profile/zettlr.com), ou junte-se ao nosso [Discord](https://go.zettlr.com/discord). Como regra geral: certifique-se sempre de atualizar o aplicativo para a versão mais recente disponível. Esta é a maneira mais fácil de se manter seguro.

## 1. Resumo Executivo: Dicas Gerais de Segurança

O Zettlr oferece grande liberdade quando se trata de trabalhar com seus arquivos Markdown. Portanto, a capacidade do Zettlr de executar código arbitrário ao importar, visualizar e exportar documentos Markdown não é uma falha de segurança, mas uma decisão de design consciente. Se impedíssemos a execução de qualquer código arbitrário, trabalhar com Markdown e exportar seus documentos o restringiria injustificadamente. Para citar um velho ditado: “Com grande poder vem grande responsabilidade.”

Dito isso, vemos a segurança como uma responsabilidade compartilhada entre os mantenedores e usuários do aplicativo. O trabalho dos mantenedores é evitar que atores maliciosos explorem fraquezas no aplicativo para prejudicá-lo de maneiras que você não pode evitar – seja porque não se pode esperar razoavelmente que você perceba isso, ou porque isso não exige que você interaja com algum documento malicioso. O trabalho dos usuários, por outro lado, é ter cautela razoável, especialmente quando se trata de trabalhar com documentos Markdown de origem externa.

Para nossos usuários, isso significa: tentar não baixar documentos Markdown de uma página externa e, se necessário, garantir que primeiro o abra como um documento bruto – ou seja, sem nenhum dos renderizadores ativo. Isso também vale para documentos que você recebe de colegas de trabalho, pois eles podem ter ignorado conteúdos maliciosos.

Verifique cada documento em busca de possíveis sinais de conteúdo incomum – links estranhos, imagens estranhas ou até mesmo código HTML, como iframes, que podem usar alguma fraqueza no Zettlr que ainda não conhecemos (a chamada vulnerabilidade de "dia zero"). Basicamente, trate documentos Markdown de origem desconhecida como seus e-mails – em vez de enviar spam, alguém que deseja obter seus dados pode lhe enviar um documento Markdown.

Isso se estende a pastas compartilhadas. Muitos de nós usamos serviços de compartilhamento de arquivos como OneDrive, Google Drive, Nextcloud, Dropbox e similares para fazer backup de documentos na nuvem ou para colaborar com outras pessoas em documentos. Quando outras pessoas têm acesso a documentos que estão sendo sincronizados em nossos computadores, há uma chance de que documentos maliciosos cheguem aos nossos computadores sem que os baixemos ativamente.

Fique de olho nas pastas que outras pessoas podem modificar – até mesmo seus colegas de trabalho. Eles podem inadvertidamente colocar documentos maliciosos que o serviço de compartilhamento em nuvem copia para o seu computador. Se você tiver uma pasta aberta como parte de um espaço de trabalho confiável no Zettlr, ele escaneará automaticamente novos documentos conforme eles chegam e os mostrará a você dentro do aplicativo. Sempre fique de olho em arquivos inesperados que aparecem em tais pastas compartilhadas – arquivos executáveis (`.exe` no Windows, arquivos sem nenhuma extensão de nome de arquivo no macOS ou Linux), Arquivos HTML que você não espera e coisas do tipo.

Por fim, ao importar ou exportar documentos com o Zettlr, há possibilidades adicionais de danos. Tanto para importações quanto para exportações, o Zettlr usa o Pandoc. O Pandoc lhe dá muita liberdade para estilizar suas exportações e torná-las bonitas, mas isso também inclui a possibilidade de novas tentativas com seus dados. Portanto, importe ou exporte apenas documentos que você examinou minuciosamente usando configurações que você entende. Leia a [Nota do Pandoc sobre segurança](https://pandoc.org/MANUAL.html#a-note-on-security) para obter mais informações sobre importações e exportações.

Recomendamos que você sempre atualize o Zettlr para a versão mais recente. Problemas de segurança serão corrigidos com novas atualizações. Também mantemos o Pandoc atualizado com atualizações. Contanto que você instale essas atualizações o mais rápido possível, você estará o mais seguro possível.

Nas seções abaixo, damos orientações específicas sobre como manter seus dados e computador seguros, mesmo que existam vulnerabilidades que ainda não descobrimos.

## 2. Compartilhamento de Arquivos na Nuvem (OneDrive, Nextcloud, Google Drive, Dropbox, etc.)

Uma maneira fácil para possíveis agentes mal-intencionados prejudicarem você e/ou seu computador pode ser por meio de serviços de compartilhamento de arquivos na nuvem, como OneDrive, Nextcloud, Google Drive, Dropbox etc. Quando você abre uma pasta no Zettlr que está sincronizada por meio desse serviço de compartilhamento de arquivos na nuvem, há um risco potencial de ataques. Portanto, tenha cuidado com as pastas que você abre no Zettlr.

O aplicativo oferece muita liberdade para construir documentos com conteúdo rico, mas isso também pode ser um vetor de ataque para agentes mal-intencionados. Eles poderiam, por exemplo, compartilhar com você um documento Markdown que inclui um elemento iframe malicioso que carrega outro documento nesta mesma pasta que pode executar código malicioso. Existem muitas maneiras potenciais de usar esses serviços de compartilhamento de arquivos em nuvem para se infiltrar em seu computador. Por definição, o Zettlr confia nas pastas que você importa e muitos relatórios de vulnerabilidades de segurança que recebemos nos últimos anos exigem esse vetor de ataque preciso.

> [!tip]
> Abra apenas arquivos e pastas de provedores de compartilhamento de arquivos em nuvem no Zettlr, onde as pessoas que têm acesso a isso são pessoas em quem você confia. Mesmo assim, tenha cuidado, pois eles podem, sem saber, adicionar arquivos maliciosos lá também. Certifique-se de confiar em cada arquivo individual presente nessas pastas compartilhadas.

## 3. Execução de código durante a leitura e gravação de documentos Markdown

Markdown é um formato perfeitamente seguro porque consiste apenas em código-fonte. Em outras palavras, o Markdown pode ser lido como está, apenas observando os vários caracteres de formatação contidos no documento.

Às vezes, porém, visualizar texto simples do Markdown pode se tornar árduo. Por exemplo, ao revisar um texto, você desejará ler as descrições dos links, mas não os links reais. Da mesma forma, ao criar uma tabela, muitas vezes você não deseja ver os muitos caracteres de formatação, mas apenas o conteúdo real da tabela.

O Zettlr tem como objetivo facilitar a visualização e a gravação do Markdown para você. Para isso, o Zettlr precisa pré-renderizar alguns elementos em seus documentos. Por exemplo, a pré-renderização de imagens é muito útil. No entanto, as imagens podem conter código malicioso. Um problema semelhante ocorre com a renderização de tabelas no Editor de Tabelas: cada célula da tabela pode conter código HTML malicioso que será executado ao renderizá-la.

Portanto, muitos dos renderizadores que tornam o Markdown legível podem executar código malicioso em documentos e colocar sua segurança em risco.

Se você só abre arquivos de fontes confiáveis, isso não deve ser um problema. No entanto, se você frequentemente precisa abrir documentos Markdown da Internet ou de fontes nas quais não pode confiar totalmente, pode fazer sentido desativar esses renderizadores para garantir que nenhum documento Markdown com código malicioso possa prejudicá-lo. Desativar esses renderizadores tornará seu código Markdown um pouco mais difícil de ler, mas também evitará que qualquer código malicioso o coloque em perigo.

Ao desativar todos os renderizadores, o Zettlr não executará acidentalmente nenhum código inseguro contido nos arquivos Markdown. Você pode alternar rapidamente entre o modo de visualização do Zettlr e o modo bruto do Zettlr usando a alternância da barra de status. Caso contrário, você pode usar a configuração correspondente.

::: warning Pasting Text
Quando você cola algum texto em um documento com modo de visualização ativo, o Zettlr tentará renderizar isso imediatamente. Se o texto na sua área de transferência contiver algum código prejudicial, ele será executado imediatamente. Portanto, esteja atento ao copiar textos aparentemente inofensivos.
:::

Uma nota final de cautela: o Zettlr também inclui a capacidade de gerar visualizações de links quando você passa o mouse sobre um link. Isso pode ser útil para ver aonde um link leva, mas se por qualquer motivo um link para um site malicioso entrar em seus documentos, o Zettlr entrará em contato com esse site malicioso para buscar informações para apresentá-lo na visualização do link. Você pode desativar as visualizações de links globalmente nas configurações. Então, o Zettlr nunca entrará em contato com nenhum outro site para buscar uma prévia do link.

## 4. Documentos Markdown Baixados da Internet

Um vetor de ataque infame é distribuir documentos Markdown com código malicioso. Portanto, a melhor aposta é nunca baixar documentos Markdown da internet.

Se você tiver que baixar um arquivo Markdown e duvidar de sua segurança, recomendamos abri-lo com um editor de texto comum com antecedência (por exemplo, Notepad no Windows, TextEdit no macOS ou qualquer um dos vários editores de texto disponíveis baseados em Linux) e remover qualquer HTML bruto e outro código incomum do arquivo antes de abri-lo no Zettlr. Além disso, verifique todos os elementos em busca de texto incomum, links, etc.

Se você ativar o modo raw, também é seguro abrir esse documento diretamente no Zettlr. Dessa forma, você obterá destaque de sintaxe, o que tornará os documentos mais fáceis de entender e verificar. É improvável que o destaque de sintaxe por si só seja um vetor de ataque.

::: tip Rule of thumb
Se um documento Markdown contiver quase exclusivamente código HTML, isso deve levantar suas suspeitas. A sintaxe Markdown não é muito útil para agentes mal-intencionados, então eles tentarão injetar HTML em seu código.
:::

## 5. Modelos Baixados da Internet

Outro vetor de ataque é distribuir modelos maliciosos. Durante as exportações, você pode especificar modelos que serão usados para compor seus documentos Markdown. Podem ser arquivos HTML, arquivos LaTeX ou até mesmo documentos Word. Todos esses arquivos podem conter código malicioso.

É provável que em algum momento você queira baixar um modelo para personalizar suas exportações. No entanto, devido à capacidade de inserir código malicioso em modelos, essa pode ser uma maneira fácil para invasores comprometerem seu computador.

Como os modelos não são escritos em Markdown, recomendamos cautela ao baixar modelos da internet. Ao contrário dos documentos Markdown, que podem ser exibidos com segurança, isso é muito mais difícil com modelos.

Se você realmente deseja baixar um modelo da internet, **certifique-se de ter alguém em quem você confia com conhecimento técnico para verificar se o documento está seguro antes de usá-lo**!

::: tip Rule of thumb
Mesmo que um colega lhe envie um modelo, certifique-se de verificá-lo novamente, pois seu colega pode ter baixado acidentalmente um modelo prejudicial e ignorado o código malicioso.
:::

## 6. Execução de Código durante Importação e Exportação

Embora você possa impedir qualquer execução de código ao ler e gravar documentos Markdown desativando todos os renderizadores e mudando para o modo “raw”, é impossível impedir a execução de código durante a importação e exportação. Para importar ou exportar corretamente seus arquivos, o Zettlr deve permitir a execução do código.

Por exemplo, se você incluir equações em seu documento e depois exportá-lo para HTML, será executado um código que renderizará corretamente essas equações. Da mesma forma, alguns modelos podem exigir código ou recursos da Internet para funcionar corretamente.

Mesmo que você não baixe nenhum modelo adicional, exportar e importar ainda pode representar um risco à segurança. Especificamente, alguns dos modelos padrão fornecidos com o Zettlr incluem recursos online. Embora sejam considerados seguros, pode acontecer, em algumas circunstâncias, que agentes mal-intencionados tenham acesso a esses recursos online e injetem código prejudicial.

Isso significa que, mesmo quando você exporta um documento Markdown que você mesmo criou sem nenhum modelo específico, ainda há uma pequena chance de que isso possa representar um risco à segurança.

::: info Consult Pandoc's Security Information
Importações e exportações são sempre facilitadas com a ajuda do Pandoc. O próprio Pandoc coletou um conjunto de recomendações de segurança que imploramos que você leia, entenda e siga para garantir que você e seu computador permaneçam seguros. [Leia a nota de segurança do Pandoc aqui](https://pandoc.org/MANUAL.html#a-note-on-security).
:::

## 7. Comandos de Exportação Personalizados

O Zettlr permite que você especifique comandos arbitrários para exportação nas configurações. Isso é útil quando você, por exemplo, usa um contêiner Docker pré-fabricado que contém uma instalação especializada do Pandoc, ou quando você deseja, por exemplo, fazer upload do arquivo em algum lugar. No entanto, isso significa que você precisa poder confiar em qualquer comando que executar. Nunca, sob nenhuma circunstância, adicione ou execute um comando personalizado nas configurações nas quais você não confia totalmente.

Os comandos de exportação personalizados também têm uma configuração que permite executá-los com ou sem acesso ao shell. Recomendamos que você mantenha esta configuração desativada para executar o comando diretamente. Alguns comandos podem não funcionar dessa maneira e requerem um shell. Tente evitar isso, pois executar um comando dentro de um shell dará aos possíveis invasores mais maneiras potenciais de colocá-lo em risco.

::: tip Rule of thumb
Sempre trate todas as exportações e importações como potencialmente inseguras.
:::
