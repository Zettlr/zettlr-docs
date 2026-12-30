# Migrando para um novo computador

Se você estiver aproveitando ao máximo a funcionalidade do Zettlr, eventualmente criará uma extensa biblioteca de espaços de trabalho, notas interconectadas e provavelmente algumas configurações personalizadas também. Quando chegar a hora de substituir seu computador, ou talvez migrar para um novo sistema operacional, você obviamente desejará levar esses dados com você.

Migrar seus dados para um novo computador envolve quatro etapas que explicamos detalhadamente nesta página:

1. Mantenha seus espaços de trabalho e [configurações do aplicativo](#application-settings) com backup. Mova seus espaços de trabalho para um local adequado no seu novo computador e mantenha os dados do aplicativo disponíveis (por exemplo, em uma chave USB ou em uma pasta no seu novo computador) para colocá-los no lugar mais tarde.
2. Instale o Zettlr no seu novo computador normalmente e inicie-o. Você deverá ser recebido com a caixa de diálogo de integração e o tutorial. Então, pare com isso de novo. Exclua o tutorial da sua pasta de documentos, se desejar.
3. Coloque todos os dados do aplicativo que você deseja migrar na pasta correspondente no seu novo computador. Em seguida, reinicie o aplicativo e verifique se tudo foi detectado corretamente.
4. Abra seus espaços de trabalho novamente, um por um, até que todos estejam funcionando novamente.
5. Por fim, [configure seu gerenciador de referências](../editor/citations.md) novamente, se aplicável.

## 1. Fazendo backup de seus dados

Há duas coisas que você precisará para fazer backup ou migrar para seu novo computador. Os primeiros são todos os seus espaços de trabalho e arquivos que contêm seu trabalho. A segunda são as configurações do seu aplicativo. Isso inclui trechos, seus perfis de exportação, qualquer CSS personalizado ou suas estatísticas de redação.

::: tip
Recomendamos que você sempre mantenha backups tanto dos seus espaços de trabalho quanto dos dados do aplicativo, mesmo que não planeje trocar de computador.
:::

### Espaços de trabalho

Recomendamos que você mantenha seus dados armazenados em backup usando algum provedor de nuvem de sua escolha (por exemplo, Nextcloud, Syncthing, Google Drive ou OneDrive). Nesse caso, configurar o mesmo provedor de nuvem no seu novo computador e esperar que ele termine de sincronizar os dados é suficiente para mover todos os seus dados para o novo computador.

::: warning Synchronizing Hidden files
Se você modificar as configurações de pasta no Zettlr (como a ordem de classificação, atribuição de um ícone ou cor personalizada), o Zettlr se lembrará disso colocando um arquivo oculto com o nome de arquivo `.ztr-directory` na pasta. Às vezes, os provedores de nuvem não sincronizam esses arquivos ocultos. Certifique-se de ativar a configuração apropriada para que seu provedor sincronize esses arquivos.
:::

Se você não usa um provedor de nuvem, copie todos os seus espaços de trabalho para um armazenamento externo ou qualquer outro meio adequado. Mova seus espaços de trabalho e arquivos para o novo computador.

Se você esqueceu onde armazenou um espaço de trabalho, clique com o botão direito do mouse no gerenciador de arquivos do Zettlr e selecione "Revelar no Finder/Explorer/Navegador de arquivos" (a redação difere dependendo do sistema operacional) no menu de contexto. Isso abrirá a pasta correspondente no navegador de arquivos do seu computador. Se você precisar localizar/fazer backup de um arquivo de nota individual — um que não faça parte de um espaço de trabalho, por exemplo —, você também pode clicar com o botão direito do mouse no gerenciador de arquivos e escolher "Revelar no Finder/Explorer/Navegador de arquivos"

### Configurações do aplicativo

A segunda parte do que você pode querer fazer backup são as configurações do aplicativo. Esses dados estão localizados no *caminho de dados do aplicativo* — um diretório de configuração cuja localização depende do seu sistema operacional:

* **Windows:** `C:\Users\<your username>\AppData\Roaming\Zettlr` (observe que “AppData” é uma pasta oculta, então você precisa garantir que as pastas ocultas mostradas sejam ou digitem manualmente o local na barra de endereço do Explorer)
* **macOS:** `/Users/<your username>/Library/Application Support/Zettlr` (abra uma janela do Finder, mantenha pressionada “Alt” enquanto abre o menu “Ir” e clique na entrada “Biblioteca” que aparece)
* **Linux:** `/home/<your username>/.config/Zettlr` (observe que `.config` é uma pasta oculta, então você pode querer usar uma linha de comando para abrir)

Depois de localizar esta pasta, salve uma cópia dos seguintes arquivos e subpastas dentro dela para mover para sua nova máquina:

* `stats.json`: suas estatísticas de escrita
* `config.json`: como configurações do aplicativo — veja a “*Nota de garantia*” abaixo
* `custom.css`: seu CSS personalizado
* `tags.json`: informações sobre suas tags codificadas por núcleos (tags regulares são migradas automaticamente porque fazem parte de seus dados)
* `targets.json`: seus alvos de escrita
* `user.dic`: seu próprio dicionário personalizado
* `defaults`: seus perfis de importação e exportação
* `snippets`: seus trechos
* `lua-filter`: Os filtros Lua usados para exportações

Os outros arquivos e pastas são parcialmente escritos pelo Electron (a estrutura que o Zettlr usa) ou dados voláteis que precisam ser recriados em seu novo computador, portanto, desconsidere-os.

## 2. Migre seus espaços de trabalho para a nova máquina

Como os espaços de trabalho do Zettlr são simplesmente pastas no seu computador e suas anotações são simplesmente arquivos de texto, mover esses dados para um novo computador é tão simples quanto copiar os backups dessas pastas e arquivos do seu computador antigo para o novo. Todos os metadados sobre suas notas e as conexões entre elas —IDs de notas, tags, etc. — são salvos nos próprios arquivos de notas individuais, o que significa que essas informações viajam junto com os arquivos.

::: tip
Se você migrar entre o mesmo sistema operacional (por exemplo, Mac para Mac, Windows para Windows ou Linux para Linux), poderá facilitar sua vida movendo os espaços de trabalho para o mesmo local no seu novo computador em que estavam no antigo. Apenas certifique-se de que o nome da sua conta de usuário permaneça o mesmo.
:::

## 3. Instale e Inicie o Zettlr

Com os backups em mãos, vá em frente e instale o Zettlr no seu novo computador. Consulte nosso [guia de configuração](./setup.md) se precisar de alguma orientação.

Depois de instalado, inicie o aplicativo. O Zettlr iniciará e criará as pastas corretas que você precisará mais tarde para migrar as configurações do seu aplicativo e o guiará pelo diálogo de integração, que você pode pular, e o cumprimentará com o tutorial. Depois de ver a janela principal, saia do aplicativo.

Opcionalmente, se desejar remover o tutorial que ele criou para você, clique com o botão direito no espaço de trabalho do tutorial antes de sair do aplicativo e selecione "Revelar no Finder/Explorer/Navegador de arquivos" (a redação depende do seu sistema operacional). Em seguida, saia do Zettlr e remova a pasta tutorial.

## 4. Migre as configurações do seu aplicativo para a nova máquina

Agora que o Zettlr foi iniciado pela primeira vez, ele criou o diretório de configuração no qual você poderá colocar os backups de configurações do aplicativo que fez. Evite adicionar ou abrir quaisquer notas ou espaços de trabalho no Zettlr até depois de copiar as configurações antigas do aplicativo.

Depois de sair do aplicativo, copie todos os backups de configurações do aplicativo que deseja manter da instalação antiga para o novo diretório de configuração (consulte as orientações acima sobre como determinar o caminho correto de dados do aplicativo para o seu sistema operacional). Se você for questionado se não há problema em substituir arquivos existentes, poderá confirmar. Agora você copiou as configurações do aplicativo do seu computador antigo.

## 5. Reabra seus espaços de trabalho

Depois de colocar os backups na sua nova máquina, você pode adicionar cada um dos espaços de trabalho — e os arquivos dentro deles — à sua nova instalação do Zettlr simplesmente acessando a opção de menu `Arquivo > Abrir espaço de trabalho …` e selecionando essa pasta de espaço de trabalho (ou `Arquivo > Abrir` se precisar importar uma nota individual que não faça parte de um espaço de trabalho). Observe que este é o mesmo processo que você usaria se estivesse adicionando qualquer outra pasta ao Zettlr.

A pasta do espaço de trabalho, incluindo as notas que ela contém, será preenchida na sua nova instalação do Zettlr. As conexões entre as notas também serão mantidas, mas se você tiver links para notas que estão em diferentes espaços de trabalho, terá que ter certeza de que também abriu essas pastas de espaço de trabalho e seus conteúdos na sua nova instalação do Zettlr.

Se você manteve a localização dos seus espaços de trabalho exatamente a mesma, o Zettlr os detectará novamente e você não precisará abri-los novamente. Apenas certifique-se de que todos os espaços de trabalho esperados foram detectados corretamente e adicione os que faltam, se necessário.

::: note Note of Reassurance
O backup que você fez do `config.json` contém a localização dos vários espaços de trabalho e notas no seu *antigo* computador. Quando você reinicia a nova instalação do Zettlr após adicionar o backup do seu arquivo `config.json` antigo, ele removerá automaticamente quaisquer caminhos para espaços de trabalho na sua configuração antiga que não consiga mais encontrar.

Ao mesmo tempo, se você adicionar quaisquer espaços de trabalho ou notas à nova instalação do Zettlr antes de restaurar o arquivo de backup `config.json`, o Zettlr esquecerá a localização dessas pastas e arquivos. Resumindo, não se preocupe quando for recebido com uma janela vazia. Suas anotações e espaços de trabalho serão restaurados assim que você os reabrir na próxima etapa. Se a localização dos seus espaços de trabalho for a mesma no seu computador antigo e no novo, você não precisará reabri-los, pois o Zettlr consegue encontrá-los novamente.

Por último, especialmente quando seus espaços de trabalho cresceram muito, iniciar o Zettlr pela primeira vez pode levar algum tempo, pois o aplicativo analisará cada arquivo e extrairá algumas informações. Essas informações são então armazenadas em cache, para que os espaços de trabalho sejam abertos muito mais rapidamente na próxima vez que você iniciar o Zettlr. Se um espaço de trabalho demorar algum tempo até aparecer, não entre em pânico!
:::

## 6. Reconecte seu gerenciador de referências

Se você estiver usando o Zettlr com um gerenciador de referências como o Zotero, precisará passar pelo processo de migração desse software. Depois que seu gerenciador de referências estiver instalado e funcionando novamente na nova máquina, você poderá reconectá-lo ao Zettlr seguindo novamente as etapas na parte “[Habilitando citações no Zettlr](/editor/citations.md#habilitando-citações)” desta documentação.
