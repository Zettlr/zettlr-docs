# Advertências

As advertências, também conhecidas como alertas ou chamadas, tornaram-se bastante populares nos últimos anos. Muitas ferramentas os suportam, assim como o Zettlr.

> [!important]
> Admoestações são um elemento sintático estranho. Embora elementos como tabelas ou notas de rodapé nem sempre sejam suportados, eles normalmente compartilham uma sintaxe comum. As advertências, por outro lado, são suportadas por uma ampla gama de ferramentas, mas às vezes com sintaxe completamente incompatível.
> 
> Por exemplo, o Pandoc suporta advertências no estilo GitHub e permite aninhá-las, o que o GitHub não faz. Por outro lado, nem o Pandoc nem o GitHub suportam títulos personalizados, enquanto o Zettlr e o Obsidian o fazem. A estrutura na qual essa mesma documentação é executada, o VuePress, suporta títulos personalizados, mas ao usar uma sintaxe diferente que é emprestada da sintaxe div cercada do Pandoc.
>
> Resumindo: é complicado.

## Sintaxe Básica

O Zettlr suporta um superconjunto de recursos de advertências no estilo GitHub. Elas são criadas como blockquotes, mas são diferenciadas por um cabeçalho personalizado que inclui uma palavra-chave que descreve o significado semântico da advertência:

```markdown
> [!note]
> Isso é uma nota.
```

A palavra-chave está rodeada por `[!` e `]`. Zettlr aceita a palavra-chave em MAIÚSCULAS e minúsculas. No total, o Zettlr implementa as palavras-chave `note`, `tip`, `important`, `warning` e `caution` — da mesma forma que o Pandoc e o GitHub suportam.

Para adicionar um título personalizado, basta adicioná-lo após a palavra-chave na primeira linha:

```markdown
> [!warning] Aviso personalizado
> Este é o conteúdo deste aviso.
```

Ao pré-renderizar advertências no Zettlr, ele as enquadrará em uma caixa com uma cor, cor de fundo e borda personalizadas. Inicialmente, ele usa as cores cinza (`nota`), verde (`dica`), roxo (`importante`), amarelo (`aviso`) e vermelho (`cuidado`). Ele vem em dois sabores, um para o modo claro e outro para o modo escuro.

Além da primeira linha especial, a sintaxe das advertências é exatamente a mesma das citações em bloco. Eles podem conter outros elementos de bloco e até mesmo outras advertências.

## Personalizando as Cores

Se a paleta de cores padrão das advertências não atender às suas preferências, você poderá alterar as cores usando [CSS personalizado] (../guides/custom-css.md). As cores das advertências são definidas usando variáveis raiz CSS. Substitua-os no seu CSS personalizado para obter o efeito desejado. As variáveis são definidas uma vez no nível `:root` e uma vez para `prefers-color-scheme: dark`.

TAs variáveis disponíveis são:

* `--zettlr-admonition-note-color`: A cor usada para a fonte e a borda
* `--zettlr-admonition-note-bg`: A cor usada para o fundo

Substitua `note` por qualquer uma das palavras-chave disponíveis para direcionar o tipo específico de advertência.

> [!caution]
> Ao substituir esses valores, você também ajusta as cores das advertências integradas do Zettlr que você pode ver, por exemplo, no gerenciador de ativos.

Para alterar outras propriedades, como o preenchimento ou a cor da borda, direcione os elementos CSS correspondentes conforme descrito em nosso [Guia CSS personalizado](../guides/custom-css.md). Como sempre, não oferecemos qualquer estabilidade para estes elementos.