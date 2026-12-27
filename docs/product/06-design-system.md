# 06. Design system

Fonte de referência para a interface. As telas aprovadas estão em [`2026-12-26-copilot-screens.html`](../superpowers/specs/assets/2026-12-26-copilot-screens.html); os dados nelas são fictícios. Em caso de divergência, vale este documento.

## Princípios
1. A interface é neutra; a cor só aparece quando informa algo.
2. A origem de cada informação está sempre visível.
3. Uma ação principal por tela.
4. O movimento responde a uma ação ou mostra progresso real.

## Cores

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `canvas` | `#ECECEC` | `#161616` | fundo |
| `panel` | `#FAFAFA` | `#1E1E1E` | áreas de trabalho |
| `card` | `#FFFFFF` | `#262626` | superfícies |
| `ink` | `#141414` | `#F2F2F2` | texto e botão principal |
| `text-2` | `#5C5C5C` | `#B4B4B4` | texto secundário |
| `line` | `#E0E0E0` | `#3A3A3A` | divisórias decorativas |
| `control` | `#767676` | `#8C8C8C` | contorno de campos e controles |
| `soft` | `#EFEFEF` | `#303030` | seleção e botão secundário |
| `graphite` | `#5F5F5F` | `#A3A3A3` | pastas e fonte local |
| `consensus` | `#2F55D4` | `#9DB2FF` | fonte Consensus |
| `positive` | `#176A43` | `#7FD6A8` | disponível, texto adicionado |
| `negative` | `#A83226` | `#FF9D92` | falha, texto removido |
| `waiting` | `#855400` | `#F0B95A` | em andamento |
| `on-ink` | `#FFFFFF` | `#161616` | texto sobre `ink` e `graphite` |
| `folder-back` | `#3F3F3F` | `#6E6E6E` | parte de trás da pasta |
| `consensus-soft` | `#E8EDFC` | `#232B4A` | fundo da etiqueta Consensus |
| `positive-soft` | `#E4F3EA` | `#1B3326` | fundo do texto adicionado |
| `negative-soft` | `#FBE9E6` | `#3E211D` | fundo do texto removido |

- Texto cumpre contraste de 4,5:1, e contornos de controle, 3:1.
- Estado nunca depende só da cor: há sempre ícone ou palavra.
- O tema segue o sistema. O escuro só é liberado após a aprovação das telas correspondentes.

## Tipografia

| Uso | Família | Peso |
|---|---|---|
| Títulos | Source Serif 4, com itálico para ênfase | 400 |
| Interface | Inter | 400, 500 e 600 |
| Código | monoespaçada do sistema | 400 |

Escala em px: 12, 14, 16, 20, 24, 32 e 56. Interface em 14, leitura em 16, nunca abaixo de 12. Fontes e ícones são servidos pelo próprio app.

## Medidas
- **Espaços:** 4, 8, 12, 16, 24, 32, 48 e 72.
- **Raios:** 8 em controles, 16 em cartões, 24 em janelas. Em elementos encaixados, o raio externo é o interno mais o espaçamento.
- **Botões:** 36 de altura, 44 em tela de toque. Só texto: 16 de cada lado. Com ícone à esquerda: 12 à esquerda e 16 à direita, com 4 entre ícone e texto. Com ícone à direita, o inverso.
- **Botão circular:** 40 no computador e 52 na barra do celular, com ícone de 24.
- **Barra do celular:** 72 de altura, até cinco colunas iguais, ícone de 24 e texto de 12.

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
| `motion-fast` | 120 ms | foco, passagem do mouse, seleção |
| `motion-base` | 200 ms | abrir, recolher, trocar de estado |
| `motion-max` | 250 ms | limite de qualquer transição |

- Entradas usam `ease-out`; mudanças de posição, `ease-in-out`.
- Indicadores de progresso podem durar mais, porque acompanham trabalho real. Nenhum progresso é simulado.
- Nada se move sozinho para decorar, e nenhuma ação espera uma animação terminar.
- Com movimento reduzido ativo, a mudança aparece sem deslocamento nem escala.

## Componentes

Base: shadcn/ui com estes tokens e ícones Phosphor. Os componentes abaixo são próprios do app.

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

### Demais componentes
Campo de tarefa com folhas empilhadas, visor de PDF e paginação numerada. A barra do percurso será mostrada e aprovada no design da Entrega 5.

## Textos da interface
- O app se chama **Alet**, escrito assim. O nome fica em um único ponto de configuração.
- Verbo que diz o que acontece: "Sincronizar pasta", "Baixar references.bib".
- O mesmo nome do início ao fim da ação.
- Erro informa o que houve e o que fazer.
- Tela vazia oferece o primeiro passo.
- Termos definidos no [modelo conceitual](03-jornada.md#modelo-conceitual).

## Referências externas

O [CodeXr UI](https://codexrui.com/components) inspirou quatro interações: pasta que se abre, etapas em cartões, progresso integrado ao envio e barra que se recolhe. **Nenhum código, imagem ou texto dele entra neste repositório:** a licença proíbe publicar o código em repositório público e copiar das prévias. Os componentes são escritos aqui, a partir das descrições acima.

Ficam de fora vidro líquido, neon, fundos fotográficos, mascotes e cenas 3D decorativas.
