# 06. Design system

Fonte de referência para a interface. As telas aprovadas estão em [`2026-12-26-copilot-screens.html`](../superpowers/specs/assets/2026-12-26-copilot-screens.html); os dados nelas são fictícios. Aquelas telas definem conteúdo e fluxo; a linguagem visual vigente é a das [referências atuais](#referências-visuais), adotadas depois. A [página inicial](#página-inicial) já segue essa linguagem. Em caso de divergência, vale este documento.

Tokens, estilos e exemplos prontos para uso estão em [`docs/design-system`](../design-system/README.md). O percurso completo pode ser visto no [protótipo navegável](https://alet-ai.netlify.app), que também permite avaliar o modo escuro.

## Princípios
1. A interface é neutra; a cor só aparece quando informa algo.
2. A origem de cada informação está sempre visível.
3. Uma ação principal por tela.
4. O movimento responde a uma ação ou mostra progresso real.

## Referências visuais
Oito imagens enviadas em 2026-12-26 substituem as anteriores. Elas são de terceiros e não entram neste repositório, que é público. O que foi adotado de cada uma:

| Referência | O que o Alet adota |
|---|---|
| Página preta com blocos brancos em degrau | blocos arredondados, título grande e contraste forte entre claro e escuro |
| Painel de componentes de uma plataforma de decoração | catálogo de estados em cartões e controles arredondados |
| Página em francês com ondas e faixa preta | faixa escura com três cartões e desenho de linha em cada um |
| Editor de mensagem | formatação acima e barra escura de ações abaixo do texto |
| Barra de filtros em duas versões | busca, filtros e exibição em uma linha, nas versões clara e escura |
| Dois painéis com código | moldura clara, título em dois tons, resultado no painel escuro |
| Dois painéis com gráfico triangular | etiquetas claras e uma única cor de informação no painel escuro |
| Página de serviços jurídicos | composição em blocos de tamanhos diferentes, traço fino e seta diagonal |

Ficam de fora rótulos em maiúsculas, numeração decorativa, emojis, objetos 3D fotográficos e texto cinza abaixo do contraste mínimo.

### Composição
- Preto, branco e cinza formam a base. O destaque vem do contraste, não de cor.
- Um painel de contraste por tela, no que a pessoa precisa ver primeiro.
- Blocos separados por 12 px, com tamanhos diferentes conforme a importância.
- Ilustração em traço fino, ligada ao assunto: folhas, fios, trechos e páginas.
- A seta diagonal indica que algo se abre em outro lugar.

## Página inicial
Aprovada em 2026-12-26 e guardada em [`2026-12-26-alet-home.html`](../superpowers/specs/assets/2026-12-26-alet-home.html). É a página vista antes da entrada; "Início" é a tela de quem já entrou.

- **Abertura:** blocos com o título em dois tons, a arte no painel escuro, os formatos aceitos e o convite à demonstração.
- **Arte:** fios finos entram dispersos, passam por um único ponto e saem como linhas de texto. Um só fio é azul, o do Consensus. Eles crescem uma vez e param; com movimento reduzido, já aparecem prontos.
- **Demonstração:** manuscrito no painel claro, trecho e página no painel escuro.
- **Sequência:** faixa escura com pasta, referências e escrita, seguida da escolha de aparência.

O protótipo carrega as fontes do Google; no app, elas são servidas localmente, como pede RNF16.

## Aparências
Cada pessoa escolhe a aparência em Perfil. As quatro usam os mesmos componentes, textos e medidas; mudam superfície, sombra, contorno e raio.

| Aparência | Raios (controle, cartão, janela) | Profundidade | Característica |
|---|---|---|---|
| Suave | 14, 24, 36 | 6 | `card` mais clara que `canvas`, sombra leve |
| Relevo (padrão) | 16, 28, 40 | 9 | superfície única, com contorno fino nos controles |
| Relevo puro | 18, 32, 44 | 10 | superfície única, relevo mais profundo |
| Vintage | 12, 16, 20 | 6 | creme, títulos em Newsreader e destaque verde-petróleo |

- O tema é `<aparência>-<modo>` em `data-theme`: `suave-claro`, `relevo-escuro`, `puro-claro`.
- Só o que se toca tem relevo; o que recebe conteúdo ou está pressionado é rebaixado. Cartões, tabelas, etiquetas e navegação que só agrupam são planos. A luz vem do alto, à esquerda.
- Manuscrito e PDF ficam em `panel`, sem relevo, em qualquer aparência.
- Sombra nunca é o único limite de um controle: todos têm contorno de 3:1, em qualquer aparência.
- Componentes usam tokens e nunca testam qual aparência está ativa.

| Token de sombra | Composição, com profundidade `d` | Uso |
|---|---|---|
| `shadow-raise` | deslocamento 0,6 d, desfoque 1,4 d | botões e aba atual |
| `shadow-raise-lg` | deslocamento d, desfoque 2,4 d | pastas e cartões que abrem algo |
| `shadow-inset` | interna, deslocamento 0,4 d, desfoque 0,9 d | campos, item atual, pressionado |

Cada sombra tem um par: luz acima, à esquerda (`#FFFFFF` no claro, `#343434` no escuro), e sombra abaixo, à direita (`#BCBCBC` e `#0D0D0D`; em Suave, `#CFCFCF` e `#101010`).

## Cores
Valores de Relevo. As diferenças das outras aparências estão na tabela seguinte.

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `canvas` | `#E8E8E8` | `#222222` | fundo e base do relevo |
| `panel` | `#FAFAFA` | `#1E1E1E` | leitura longa: manuscrito e PDF |
| `night` | `#0C0C0C` | `#0C0C0C` | painel de contraste, com os tokens do modo escuro |
| `card` | `#E8E8E8` | `#222222` | cartões, tabelas e janelas |
| `field` | `#E8E8E8` | `#222222` | fundo de campos |
| `ink` | `#141414` | `#F2F2F2` | texto e botão principal |
| `text-2` | `#555555` | `#B4B4B4` | texto secundário |
| `line` | `#D6D6D6` | `#3A3A3A` | divisórias decorativas |
| `control` | `#767676` | `#8C8C8C` | contorno de referência |
| `control-line` | `#767676` | `#8C8C8C` | contorno de campos, abas e progresso |
| `button-line` | `#767676` | `#8C8C8C` | contorno do botão secundário |
| `soft` | `#E8E8E8` | `#222222` | seleção e botão secundário |
| `graphite` | `#5F5F5F` | `#A3A3A3` | pastas e fonte local |
| `consensus` | `#2F55D4` | `#9DB2FF` | fonte Consensus |
| `positive` | `#176A43` | `#7FD6A8` | disponível, texto adicionado |
| `negative` | `#A83226` | `#FF9D92` | falha, texto removido |
| `waiting` | `#7D4E00` | `#F0B95A` | em andamento |
| `on-ink` | `#FFFFFF` | `#161616` | texto sobre `ink` e `graphite` |
| `folder-back` | `#3F3F3F` | `#6E6E6E` | parte de trás da pasta |
| `consensus-soft` | `#E8EDFC` | `#232B4A` | fundo da etiqueta Consensus |
| `positive-soft` | `#E4F3EA` | `#1B3326` | fundo do texto adicionado |
| `negative-soft` | `#FBE9E6` | `#3E211D` | fundo do texto removido |

| Token | Suave, claro | Suave, escuro | Relevo puro |
|---|---|---|---|
| `canvas` | `#E8E8E8` | `#1C1C1C` | igual a Relevo |
| `card` | `#F4F4F4` | `#262626` | igual a Relevo |
| `field` | `#FAFAFA` | `#202020` | igual a Relevo |
| `soft` | `#ECECEC` | `#303030` | igual a Relevo |

- Texto cumpre contraste de 4,5:1 nas quatro aparências. O contorno de campos e botões cumpre 3:1 nas quatro.
- Estado nunca depende só da cor: há sempre ícone ou palavra.
- O modo padrão é Claro. A pessoa pode escolher Escuro ou acompanhar o sistema. O escuro só é liberado após a aprovação das telas correspondentes.

## Tipografia

| Uso | Família | Peso |
|---|---|---|
| Títulos e interface | Inter | 400, 500 e 600 |
| Manuscrito e trechos de fontes | Source Serif 4 | 400 |
| Código | JetBrains Mono | 400 |

Títulos usam peso 400 e espaço entre letras de -0,01 a -0,035 em. A serifa é a voz do artigo e não aparece em títulos da interface. Título em dois tons usa `control` na parte de apoio, sempre com 24 px ou mais.

Escala em px: 14, 16, 18, 20, 24, 28, 40 e 64. Interface em 16; 14 só em etiquetas, atalhos e contagens. A leitura começa em 18 e pode ser ajustada para 16, 20 ou 24, com até 75 caracteres por linha. Fontes e ícones são servidos pelo próprio app.

## Medidas
- **Espaços:** 4, 8, 12, 16, 24, 32, 48 e 72.
- **Raios:** conforme a [aparência](#aparências). Em elementos encaixados, o raio externo é o interno mais o espaçamento.
- **Botões e campos:** 44 de altura. Só texto: 16 de cada lado. Com ícone à esquerda: 12 à esquerda e 16 à direita, com 4 entre ícone e texto. Com ícone à direita, o inverso.
- **Botão circular:** 44 no computador e 52 na barra do celular, com ícone de 24.
- **Barra do celular:** 72 de altura, até cinco colunas iguais, ícone de 24 e texto de 14.

## Larguras

| Largura | Comportamento |
|---|---|
| até 480 | uma coluna, barra inferior |
| 481 a 768 | uma coluna larga, barra inferior |
| 769 a 1024 | dois painéis, com fontes em gaveta |
| 1025 a 1440 | três painéis, com fontes recolhíveis |
| acima de 1440 | três painéis abertos |

## Movimento

| Token | Valor | Uso |
|---|---|---|
| `motion-fast` | 150 ms | foco, passagem do mouse, seleção |
| `motion-base` | 200 ms | abrir, recolher, trocar de estado |
| `motion-max` | 250 ms | limite de qualquer transição |

- Entradas usam `ease-out`; mudanças de posição, `ease-in-out`.
- Indicadores de progresso podem durar mais, porque acompanham trabalho real. Nenhum progresso é simulado.
- Nada se move sozinho para decorar, e nenhuma ação espera uma animação terminar.
- Com movimento reduzido ativo, a mudança aparece sem deslocamento nem escala.

## Componentes

Base: shadcn/ui com estes tokens e ícones Onyx (`@sit-onyx/icons`, Apache 2.0). Os componentes abaixo são próprios do app.

### Pasta
Entrega 1. Representa uma pasta do acervo, em grafite.

| Estado | Aparência e comportamento |
|---|---|
| Normal | pasta fechada, nome e quantidade de arquivos |
| Mouse ou foco | a aba se abre e mostra até três folhas; o contorno de foco é visível |
| Carregando | contagem substituída por "Lendo a pasta" |
| Erro | ícone de alerta e "Autorizar de novo" |
| Vazio | pasta aberta sem folhas e "Nenhum arquivo aceito" |

A abertura é um complemento visual. Nome, quantidade e ação estão disponíveis sem ela, inclusive no toque.

### Sincronização
Entrega 1. O progresso faz parte da própria área de envio.

| Estado | Aparência e comportamento |
|---|---|
| Normal | resumo da última sincronização e "Sincronizar pasta" |
| Foco | contorno visível no botão e na área |
| Carregando | barra com contagem real, "18 de 42 arquivos", e "Cancelar" |
| Erro | quantos falharam, motivo e "Tentar de novo" |
| Vazio | "Escolher pasta", com os formatos aceitos |

Cancelar interrompe os envios seguintes e mantém os concluídos.

### Linha de arquivo
Entrega 1.

| Estado | Ícone e palavra | Cor |
|---|---|---|
| Enviando | seta para cima | `waiting` |
| Na fila | relógio | `text-2` |
| Indexando | indicador de progresso | `waiting` |
| Disponível | confirmação | `positive` |
| Falhou | alerta, motivo e "Tentar de novo" | `negative` |

### Estado da referência
Entrega 1.

| Estado | Palavra de apoio | Cor |
|---|---|---|
| Confirmada | pronta para citar | `positive` |
| Conferir | há uma sugestão ou divergência | `waiting` |
| Incompleta | faltam campos, listados na linha | `waiting` |
| Retratada | não pode ser citada | `negative` |

Conferir e Incompleta compartilham a cor e se distinguem por ícone e palavra.

### Etiqueta de origem
`Minha pasta` em grafite e, a partir da Entrega 4, `Consensus` em azul. Sempre com ícone e palavra.

### Navegação lateral
Versão completa, com 240 px, e versão recolhida, com 72 px, só com ícones. No Manuscrito, começa recolhida para dar espaço ao texto e ao PDF.

| Estado | Aparência e comportamento |
|---|---|
| Normal | ícone e nome, ou só ícone quando recolhida |
| Foco ou mouse | na versão recolhida, o nome aparece ao lado |
| Carregando | os itens permanecem; só o conteúdo da página carrega |
| Erro | não se aplica; erros aparecem na página |
| Vazio | não se aplica |

A preferência de recolher é lembrada. O botão informa a leitores de tela se a barra está aberta.

### Etapas do coautor
Entrega 3. Cada passo é um cartão: buscar, ler trechos, redigir e conferir citações.

| Estado | Aparência e comportamento |
|---|---|
| Normal | pilha recolhida em uma linha, "4 etapas concluídas", que se abre |
| Foco | contorno visível; Enter abre e fecha |
| Carregando | etapa atual aberta, anteriores recolhidas, com "Interromper" |
| Erro | etapa que falhou permanece aberta, com motivo |
| Vazio | nenhuma etapa antes do primeiro pedido |

Quando a resposta chega, a pilha se recolhe e continua disponível. Cada mudança de etapa é anunciada a leitores de tela.

### Cartão de proposta
Entrega 3. Texto anterior, texto novo e evidências, com "Aprovar" e "Recusar". Adições e remoções têm sinal, além de cor. As evidências ficam visíveis sem clique.

### Área de trabalho do manuscrito
**[proposta]**, em avaliação no protótipo. Ainda não altera requisitos nem entregas.

- **Painéis:** Sugestões e fontes, texto e PDF, com largura ajustável e guardada no navegador. Os três aparecem juntos a partir de 1700 px. Entre 1181 e 1699 px, Sugestões e PDF se alternam ao lado do texto, para preservar a linha de leitura. Até 1180 px, um painel por vez, em abas.
- **Percurso:** Pesquisa, Escrita, Integridade, Revisão por pares, Revisão e Finalização. A integridade, conferida em 2.5 e 4.5, bloqueia citação sem suporte. Estrutura, integridade e parecer exigem uma lista de conferência; no parecer, a pessoa registra a própria avaliação antes de ver a do painel.
- **Comandos:** Ctrl K abre a lista, Ctrl S compila, Ctrl Enter aceita o próximo trecho e Ctrl ponto alterna o modo foco. No Mac, a tecla é ⌘.
- **Citação:** no texto, no LaTeX ou no PDF, abre a afirmação ao lado do trecho da fonte, com o resultado da auditoria. O mouse abre, e o clique fixa.
- **Sugestões:** cada trecho é decidido em separado e pode ser aceito, editado, rejeitado ou desfeito. Não há aceite em lote. Correção de citação só aparece quando a pessoa pede.
- **Escopo:** o painel informa as fontes em uso e as citações a auditar. A edição recusa referência que não esteja confirmada.
- **Custo:** busca ampla no Consensus e revisão por pares pedem confirmação antes de começar, mostram a etapa, podem ser canceladas e não bloqueiam a escrita.

As razões e as medições estão em [08. Evidências](08-evidencias.md).

### Seletor de aparência
Entrega 1, em Perfil. Quatro opções com amostra, Suave, Relevo, Relevo puro e Vintage, e o modo: Sistema, Claro ou Escuro.

| Estado | Aparência e comportamento |
|---|---|
| Normal | opção atual com contorno forte e sinal de confirmação |
| Foco | contorno visível; as setas trocam de opção |
| Carregando | a mudança aparece na hora e é guardada em seguida |
| Erro | a escolha vale nesta sessão, com "Não foi possível guardar. Tentar de novo" |
| Vazio | não se aplica; sem escolha, vale Relevo |

### Painel de contraste
Entrega 1. Dois painéis em uma moldura `panel` de 12 px: o claro explica, o escuro mostra o resultado. O escuro usa `night` e recebe os tokens do modo escuro da mesma aparência. Até 640 px, um fica sobre o outro. Ele não depende da liberação do modo escuro.

### Barra de filtros
Entrega 1. Título e ação principal na primeira linha; busca, filtros e exibição em lista ou grade na segunda.

| Estado | Aparência e comportamento |
|---|---|
| Normal | sem filtro ativo, "Limpar filtros" não aparece |
| Foco | contorno visível em cada controle |
| Carregando | a barra permanece; só a lista carrega |
| Erro | mensagem no lugar da lista, com "Tentar de novo" |
| Vazio | "Nenhuma referência com estes filtros" e "Limpar filtros" |

### Barra do editor
Entrega 2, com "Pedir ao coautor" na Entrega 3. Formatação acima do manuscrito; citação, equação, figura e coautor em uma barra escura abaixo. O texto fica em `panel`, com Source Serif 4 e sem relevo.

### Demais componentes
Campo de tarefa com folhas empilhadas, visor de PDF e paginação numerada. A barra do percurso será mostrada e aprovada no design da Entrega 5.

## Textos da interface
- O app se chama **Alet**, escrito assim, em Inter, peso 500. O nome fica em um único ponto de configuração.
- Verbo que diz o que acontece: "Sincronizar pasta", "Baixar references.bib".
- O mesmo nome do início ao fim da ação.
- Erro informa o que houve e o que fazer.
- Tela vazia oferece o primeiro passo.
- Termos definidos no [modelo conceitual](03-jornada.md#modelo-conceitual).

## Referências externas

O [CodeXr UI](https://codexrui.com/components) inspirou quatro interações: pasta que se abre, etapas em cartões, progresso integrado ao envio e barra que se recolhe. **Nenhum código, imagem ou texto dele entra neste repositório:** a licença proíbe publicar o código em repositório público e copiar das prévias. Os componentes são escritos aqui, a partir das descrições acima.

Ficam de fora vidro líquido, neon, fundos fotográficos, mascotes e cenas 3D decorativas.
