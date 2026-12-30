# Migrando da Obsidiana

Muitos usuários escolhem o Zettlr depois de já terem gasto uma quantidade considerável de
tempo trabalhando com a ferramenta de anotações Obsidian. Felizmente, Obsidian e
Zettlr são, em sua maioria, compatíveis. Como tal, você poderá levar todos
suas anotações da Obsidian com você sem complicações. Na verdade, muitos usuários do Zettlr
são até capazes de executar ambas as ferramentas ao mesmo tempo.

Neste guia, descrevemos as etapas gerais que você precisará seguir para mover seu
"cofre" para Zettlr e algumas coisas adicionais a considerar.

## Migrando seu "Cofre" para Zettlr

Antes de poder trabalhar com suas notas existentes, você terá que apontar o Zettlr para
seu "cofre" de obsidiana Um "cofre" é apenas um termo sofisticado para pasta e todos os seus
as notas são armazenadas nessa pasta como documentos Markdown normais.

::: tip
Os "cofres" da Obsidiana são equivalentes aos do Zettlr
[Espaços de trabalho](../first-time-users/workspaces.md).
:::

Para abrir este "cofre" no Zettlr, basta abrir o aplicativo, selecionar "Abrir espaço de trabalho"
(atalho: <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>) e navegue até
seu "cofre" Selecione-o para abri-lo como um espaço de trabalho. Depois que o Zettlr indexar tudo
arquivos nessa pasta, ele mostrará o "cofre" no gerenciador de arquivos.

::: caution Obsidian "vaults" vs. Zettlr's Workspaces
A Obsidian trata seus "cofres" de maneira diferente do que a Zettlr trata seus espaços de trabalho.
O Zettlr pretende usar uma estrutura de arquivos mais organizada, enquanto o Obsidian
basicamente despeja todas as notas em uma única pasta grande. Dito isto,
O Obsidian também permite que você gerencie vários "cofres", que você pode
considere ao planejar usar Obsidian e Zettlr lado a lado. Para conseguir alguns
inspiração, dê uma olhada no
[documentação de espaços de trabalho](../first-time-users/workspaces.md).
:::

## Diferenças entre Obsidian e Zettlr

Embora o Zettlr seja muito flexível e possa funcionar com arquivos Markdown criados por
Obsidiana, existem algumas distinções notáveis que você deve ter em mente
maximizar a compatibilidade entre Obsidian e Zettlr.

Primeiro, embora o Zettlr se mantenha estritamente de acordo com a especificação padrão de
Markdown, Obsidian é mais indulgente. Os arquivos Zettlr funcionarão sem modificações
em qualquer outro editor Markdown, incluindo Obsidian, mas o mesmo não é verdade para
Arquivos de obsidiana.

Obsidian usa alguma sintaxe não padrão da qual você deve estar ciente. Mais
notavelmente, embora tanto Obsidian quanto Zettlr entendam a mesma forma de Wikilink
sintaxe (por exemplo: `[[Este é um link para outro arquivo|my-file.md]]`), Obsidian também
permite que os usuários vinculem *imagens* dessa maneira. Embora a Obsidian entenda essa sintaxe,
Zettlr não. No entanto, o Obsidian possui uma configuração que você pode usar para garantir o
O aplicativo usa sintaxe padrão para criar links para suas imagens. Então, Zettlr também poderá
para abri-los.

## Usando Obsidian e Zettlr lado a lado

Muitos usuários optam por usar Obsidian e Zettlr lado a lado. Já que ambas as ferramentas são
amplamente compatível, com a principal diferença sendo a experiência do usuário
(Obsidian é mais afinado para anotações curtas, enquanto Zettlr é afinado
para projetos de escrita longos e estruturados), isso é facilmente alcançável.
Normalmente, tanto o Obsidian quanto o Zettlr devem ser capazes de detectar quaisquer alterações que
você cria arquivos a partir da respectiva outra ferramenta e, portanto, deve funcionar nativamente
lado a lado.

Haverá algumas pequenas inconsistências, no entanto. Primeiro, Obsidian não
suporta projetos Zettlr e não pode ler ou analisar os arquivos do projeto. Então, enquanto você
pode configurar projetos de exportação complexos com vários arquivos e específicos
ao fazer pedidos no Zettlr, você não poderá aproveitar essas informações no Obsidian.
Mas você poderá editar arquivos dentro de qualquer projeto facilmente no Obsidian. Você
só terá que lembrar de mudar para o Zettlr para poder exportar
seus projetos corretamente.

## Mudando totalmente para Zettlr

Caso você queira mudar totalmente para Zettlr e parar de usar Obsidian, nós
recomendo que você reserve uma tarde para reorganizar um pouco suas anotações para que você
obtenha o máximo uso de Zettlr.

Aqui estão algumas das etapas que recomendamos seguir antes de desinstalar o Obsidian:

* Se você estiver usando um único "cofre", recomendamos dividir os arquivos
  em vários espaços de trabalho para uso no Zettlr. Você pode fazer isso, por exemplo, por
  filtragem para tags específicas ou uso de uma "Base" como base para mover um conjunto
  de arquivos em pastas diferentes. Recomendamos consultar o
  [documentação de espaços de trabalho](../first-time-users/workspaces.md) para alguns
  inspiração de onde começar.
* Certifique-se de trocar qualquer sintaxe não padrão que o Obsidian usa por regular
  Sintaxe Markdown (por exemplo, transformar imagens do Wikilink em imagens normais e certificar-se
  você não usa nenhuma sintaxe fornecida exclusivamente por um plugin Obsidian).
* Verifique se suas notas ou fluxos de trabalho não dependem de nenhum plugin Obsidian,
  porque estes não serão suportados pelo Zettlr.
