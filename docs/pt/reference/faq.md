# Perguntas Frequentes

## Tentei instalar o Zettlr no Windows, mas há um aviso de segurança dizendo que eu não deveria instalar o aplicativo!

O Zettlr usa assinatura de código conforme recomendado pela Microsoft e pela Apple para garantir que você instale apenas software confiável. Entretanto, no Windows, um aplicativo precisa de uma quantidade suficientemente grande de instalações para suprimir esse aviso de segurança. Essa "confiança" é atribuída a um certificado de assinatura de código, não ao aplicativo em si. Como o Zettlr usa certificados emitidos por particulares, eles têm vida útil limitada. O certificado atual é válido até 2025, após o qual o Zettlr será assinado utilizando um novo certificado que deverá passar novamente por todo o processo. Contanto que você baixe o Zettlr [de nossa página inicial](https://www.zettlr.com/download) ou da [página de lançamentos do GitHub](https://github.com/Zettlr/Zettlr/releases) (ambos são os mesmos arquivos), você pode instalar o aplicativo com segurança e ignorar o aviso.

## Não consigo ignorar o aviso de segurança no Windows e, portanto, não consigo instalar o aplicativo!

Em muitas empresas, o departamento de TI impõe restrições para que você não possa ignorar um aviso de segurança por conta própria e, portanto, não possa instalar o aplicativo. Se você trabalha em um ambiente tão restrito, pode ser melhor apenas falar com seu departamento de TI e pedir que eles coloquem o Zettlr na lista de permissões para que você (ou seus administradores) possam instalar o aplicativo. Se eles tiverem dúvidas sobre as origens e/ou confiabilidade, pode ser melhor direcioná-los [para o repositório GitHub do Zettlr](https://github.com/Zettlr/Zettlr).

## O macOS me pergunta se eu quero instalar "XCode Commandline tools" quando eu iniciar o Zettlr

O Zettlr integra-se ao Git detectando repositórios em seu sistema e exibindo informações relevantes nas propriedades do diretório. Após a inicialização, o Zettlr confirma a instalação do `git` em sistemas Windows e Linux por meio de uma verificação direta. No macOS, se `git` estiver ausente, o sistema solicita a instalação de "ferramentas de linha de comando do XCode", que inclui `git`. Infelizmente, este prompt não pode ser suprimido de forma confiável. Os usuários devem recusar repetidamente o prompt ao abrir o Zettlr ou optar por instalar as ferramentas de linha de comando. A instalação dessas ferramentas é segura e discreta, oferecendo benefícios adicionais. Para obter mais detalhes sobre as ferramentas de linha de comando, consulte [este tópico de discussão da Apple] (https://developer.apple.com/forums/thread/13781). Mais informações podem ser encontradas no [problema relacionado do GitHub] (https://github.com/Zettlr/Zettlr/issues/4709).

## Removi a pasta do tutorial do meu computador e agora não consigo recuperá-la!

Quando o Zettlr detecta que está sendo executado pela primeira vez em um computador, ele copia automaticamente uma pasta com alguns arquivos Markdown para sua pasta Documentos. Esses arquivos Markdown contêm algumas introduções básicas sobre como usar o Zettlr. No entanto, eles só serão copiados uma vez. Para obter esses arquivos, caso mais tarde você perceba que gostaria de revisitar o tutorial, você tem duas opções:

* Renomeie ou remova o arquivo `config.json` do diretório de dados do seu aplicativo. Se esse arquivo não estiver lá, o Zettlr pensará que ele está sendo executado pela primeira vez e copiará o tutorial novamente.
* Basta [baixar a pasta diretamente da fonte](https://github.com/Zettlr/Zettlr/tree/develop/static/tutorial) (observe que este local pode mudar).

## Há algum plano de portar o Zettlr para celulares e mesas, para Android ou iOS?

Estamos recebendo cada vez mais solicitações de versões móveis do Zettlr. Estamos muito felizes que você goste do Zettlr o suficiente para querer tê-lo em todos os seus dispositivos, e adoraríamos realizar seu desejo! Infelizmente, porém, nossos recursos são suficientes para manter o desenvolvimento do Zettlr funcionando, e adicionar mais trabalho simplesmente não é possível no momento.

## O que é Markdown?

Markdown é uma linguagem de marcação simples que permite escrever texto tão complexo quanto usar software de escritório padrão, mas com muito menos desordem. Em vez de ter que selecionar manualmente todas as opções de formatação, no Markdown, digitar um `#` é suficiente para indicar um título! Quer ouvir mais? Em seguida, vá para a [documentação sobre Markdown](../first-time-users/writing-markdown.md)!

## Tenho um limite muito rigoroso de caracteres ou palavras para um texto, mas a contagem de caracteres/palavras do Zettlr está errada!

Ao escrever texto no Zettlr, você está escrevendo um *código-fonte* que é exportado para PDF, um documento do Word ou qualquer formato necessário. Durante essa exportação, o texto será "compilado", o que significa: as citações serão renderizadas corretamente, uma lista de referências será adicionada, marcadores serão convertidos em uma lista adequada, etc. O próprio Zettlr apenas "vê" o código-fonte e, portanto, conta os caracteres presentes no seu arquivo, que serão diferentes do documento exportado.

A contagem real de palavras ou caracteres no arquivo final exportado pode, portanto, variar com base em muitas variáveis:

* O estilo de citação que você usa — alguns são mais prolixos do que outros
* Algum código pode ser removido completamente
* Alguns modelos podem gerar páginas de título ou tabelas de conteúdo, o que aumenta a contagem de palavras/caracteres

Zettlr não pode levar em conta todas essas variáveis. Portanto, aqui estão algumas dicas para ajudar você a atingir a meta:

1. A maioria dos professores não se importará se você ultrapassar a marca em algumas palavras ou caracteres, desde que seja razoável.
2. Se você tiver que enviar algo em PDF, ninguém se sentará e contará os caracteres ou palavras visíveis.
3. Se por algum motivo você não conseguir exceder o limite nem em uma única palavra ou caractere, tente **subestimar** e exporte-o quando chegar à linha de chegada para visualizar o caractere real ou a contagem de palavras. Depois de algumas vezes, você terá uma boa noção de quanto tempo o documento exportado ficará com base na contagem de palavras/caracteres do Zettlr.

## If I don't want to use Zettlr anymore, what would I need to do to switch programs?

Simply uninstall Zettlr and begin using another program of your choice. Zettlr does not mess with your files. If you have been using Projects or modified the directories, there will be small files named `.ztr-directory` present in some folders. To remove them, simply reset the sorting of directories to default, and remove all projects prior to uninstalling the app (or manually remove these files afterwards).

## Qual é a formatação correta do URI para links Markdown?

Por padrão, o Zettlr renderiza links Markdown no formato `[Your Link Text](your-link)` para serem clicáveis (ao manter pressionado `Cmd` ou `Ctrl`). No entanto, os links Markdown podem apontar tanto para sites quanto para outros arquivos no seu computador. Você pode omitir muitas informações do seu link, e o Zettlr usa uma heurística para determinar as informações por conta própria, mas pode inferir um contexto falso para o que você pretende. Veja como funciona:

- Os links com todas as informações presentes (um protocolo e um caminho totalmente qualificado) não serão alterados. Exemplos: `file:///home/foo/documents/test.md` e `http://www.example.com/`.
- Links relativos com o protocolo `file://` serão convertidos em absolutos. Exemplo: `file://./relative/file.md` se tornará `file:///home/foo/documents/relative/file.md`.
- Presume-se que links sem protocolo tenham `https://`. Exemplo: `www.zettlr.com` se tornará `https://www.zettlr.com`.
- Caminhos de arquivo absolutos, mas sem o protocolo `file://`, ele terá esse prefixo. Exemplo: `/home/bar/documents/absolute.md` se tornará `file:///home/bar/documents/absolute.md`.
- Caminhos de arquivo relativos com e sem o indicador relativo (`./`) serão convertidos em caminhos de arquivo absolutos. Exemplo: `./more/relative.md` e `more/relative.md` se tornarão `file:///home/foo/documents/more/relative.md`. **Exceção**: Eles residem na mesma pasta: `file.extension` será tratado como um URI (exceto que o arquivo é `.md`).

Resumindo: se você está preocupado com a forma como seus links são tratados, seja mais explícito. Duas regras gerais podem ser usadas para forçar o Zettlr a tratar um link como um arquivo ou link da web: Anexe um `./` para solicitar explicitamente um link de _arquivo_ e anexo `/` para solicitar explicitamente um link de _web_.

## Os links internos não abrem o arquivo correspondente!

Caso os links internos usados para interligar arquivos não funcionem como esperado, certifique-se de ter feito o seguinte:

1. O link é reconhecido? Esses links são encapsulados por `[[` e `]]`. Quando o Zettlr reconhece um link interno, ele o colore e, se você passar o cursor do mouse sobre ele, uma dica de ferramenta deverá aparecer fornecendo algumas informações iniciais sobre o arquivo ou informando que o arquivo fornecido não foi encontrado.
2. Você pressionou a tecla `Cmd` ou `Ctrl` ao clicar no link? Clicar com o mouse em algum lugar do texto significa que você pretende editar o texto, então você tem que dizer ao Zettlr que você realmente quer seguir o link.
3. Você usou um nome de arquivo ou ID válido? O Zettlr só abre arquivos que _exatamente_ tenham o ID fornecido ou o nome de arquivo fornecido (não diferencia maiúsculas de minúsculas). Se nada acontecer ao clicar no link, isso certamente significa que um arquivo com o ID ou nome de arquivo fornecido não existe no sistema. Observe que você deve omitir a extensão do arquivo ao criar um link. Por exemplo, para criar um link para `my-file.md`, você só precisa colocar `my-file` entre colchetes.
4. O arquivo está atualmente carregado no Zettlr? A vinculação interna só funciona se o Zettlr tiver lido o arquivo.

## Conheço o LaTeX e quero usá-lo dentro dos meus arquivos Markdown também. Isso é possível?

Sim. Basta escrever suas instruções `LaTeX` onde você quiser. Assim que você exportar para PDF, o Pandoc cuidará do resto e as instruções serão interpretadas pelo mecanismo de PDF. Infelizmente, o realce de sintaxe `LaTeX` não é suportado. Além disso, observe que o Pandoc limpará todos os blocos `LaTeX` antes de exportar para qualquer coisa que não seja PDF, o que significa que os blocos dentro de `\begin` e `\end`, por exemplo, estarão completamente ausentes do arquivo final do Office. Na exportação HTML, todos os blocos `LaTeX` serão mantidos, mas não convertidos para outra coisa.

## Não consigo alinhar o texto justificado ou correto!

Não é um bug, é um recurso: o Markdown não tem os respectivos sinais de formatação porque o texto deve sempre ser justificado ou alinhado à esquerda (para linguagens LTR) e, portanto, não pertence ao conjunto de formatos de bloco necessários que o Markdown oferece. No entanto, você ainda pode usar comandos `LaTeX` para renderizá-los à esquerda ou à direita. Basta incluir o texto que você deseja alinhar à direita ou justificar em `\begin{<option>}` e `\end{<option>}`, onde `<option>` pode se referir a `flushleft`, `flushright` ou colocar um `\justify` na frente de um parágrafo que você deseja justificar. [Saiba mais em sharelatex.com](https://www.sharelatex.com/learn/Text_alignment).

## Na saída PDF, quero que certos títulos não sejam numerados/não listados no Índice

Esta é uma característica especial do Pandoc. Adicione as classes especiais `-` (simplesmente um menos) ou `.unlisted` respectivamente. O sinal de menos impede números, enquanto “não listado” impede que o título apareça no índice. Observe que isso se aplica apenas à saída PDF.

Exemplos:

```marcação
# Este título não será numerado, mas no ToC {-}

# Este título será numerado, mas não no ToC {.unlisted}

# Este título não será numerado e ficará oculto no ToC {- .unlisted}
```

::: note
Observe que esses colchetes precisam ser a última coisa na linha. Mesmo comentários posteriores quebrarão esse comportamento.
:::

## Quero usar quebras de linha únicas e não criar novos parágrafos. Quando simplesmente aperto Enter uma vez, ele remove a quebra de linha única!

Para forçar o Pandoc a renderizar quebras de linha simples dessa forma, termine sua linha com uma barra invertida (`\`) ou dois espaços. A barra invertida e os dois espaços não serão renderizados no arquivo exportado.

## O Zettlr parece não encontrar o LaTeX, que mesmo assim está instalado!

Isso pode acontecer caso seu computador decida instalar o software em um diretório não padrão. O Zettlr fará o possível para localizar os aplicativos, mas poderá falhar se eles estiverem enterrados em algum lugar. Certifique-se de que o binário xelatex esteja dentro do seu PATH.

## Ao exportar para PDF, recebo constantemente mensagens de erro!

Pode acontecer de você receber certos erros ao tentar exportar seus arquivos. Existem dois tipos comuns de erros, que você pode resolver sozinho.

O erro mais comum é assim:

**Erro LaTeX: Arquivo \<algum nome\>.sty não encontrado.**

Isso significa simplesmente que um determinado pacote não foi encontrado (eles terminam em `.sty`). No Windows, esses pacotes devem ser instalados automaticamente assim que forem necessários (pode aparecer uma janela solicitando confirmação); no macOS e Linux você simplesmente precisa executar o comando `tlmgr install <some name>`.

::: note
Observe que alguns arquivos `.sty` fazem parte de pacotes maiores. A maneira mais fácil de descobrir qual pacote instalar é ir para [a página inicial do CTAN](https://ctan.org/) e procurar o nome do pacote (o nome do arquivo sem o `.sty`). Você verá então na seção "Contido em" o nome real do pacote que você deve instalar. Exemplo: [O pacote `footnote.sty`](https://ctan.org/pkg/footnote) está contido no pacote `mdwtools`, portanto, em vez de executar `tlmgr install footnote`, você deve executar `tlmgr install mdwtools`.
:::

Em caso de outros erros, o Zettlr permite copiar e colar o texto da mensagem de erro, pois em quase todos os casos, uma breve pesquisa no Google leva a uma solução. E se isso não acontecer, a comunidade poderá ajudá-lo melhor se perceber o erro que você está recebendo.

## Encontrei um bug!

Isso é uma ótima notícia! Bem, não é ótimo, mas é bom que você tenha encontrado! Neste caso, acesse [GitHub](https://github.com/Zettlr/Zettlr/) e abra um problema para que saibamos o que está acontecendo e possamos resolver o bug.

## Tenho uma solicitação de recurso! / Tenho uma sugestão para tornar um recurso mais eficiente!

Que bom ouvir isso! Dependemos sempre da experiência de outras pessoas com o aplicativo para melhorar sua eficiência e usabilidade em diferentes situações. Nesse caso, acesse [GitHub](https://github.com/Zettlr/Zettlr/) e abra um problema para que possamos resolvê-lo imediatamente.

## E quanto à minha privacidade? O Zettlr transferiu algum dado ou não preciso que eu me preocupe?

Zettlr prioriza a privacidade. Ele não envia nenhum dado e é totalmente funcional offline. No entanto, sempre que você abrir o Zettlr ou usar o item de menu correspondente, o Zettlr se conectará à API do Zettlr para recuperar uma lista de todos os lançamentos. Esta lista é então usada para determinar se você está ou não usando a versão mais recente. Durante a conexão, o servidor Zettlr recebe seu endereço IP, essas informações serão armazenadas por no máximo 30 dias (usando logrotação), o que é bastante comum entre servidores. Essas informações nunca sairão do nosso servidor e serão usadas apenas durante incidentes para determinar o que aconteceu. Após os 30 dias, o acesso será removido dos logs do servidor. Somos Open Source, não Facebook.