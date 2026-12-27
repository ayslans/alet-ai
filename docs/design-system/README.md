# Design system do Alet

> As regras de produto, com requisitos e estados por entrega, estão em [06. Design system](../product/06-design-system.md). Esta pasta reúne o que se usa para construir: tokens, estilos e componentes. Em caso de divergência, vale o documento 06.

| Arquivo | Conteúdo |
|---|---|
| [`tokens.json`](tokens.json) | cores, tipografia, espaços, raios e sombras nas oito combinações de tema |
| [`alet.css`](alet.css) | os mesmos tokens como variáveis CSS, com as classes dos componentes |
| [`components/`](components) | descrição e exemplo de cada componente |
| [`LICENSE-icons.txt`](LICENSE-icons.txt) | licença Apache 2.0 dos ícones Onyx |
| [`index.html`](index.html) | catálogo com todos os exemplos e troca de tema. Abra o arquivo no navegador |

O uso em telas completas está no [protótipo navegável](https://alet-ai.netlify.app).

O Alet é um copiloto científico em LaTeX. A interface é neutra, serena e próxima do papel: a pessoa lê, decide e escreve, e a cor aparece somente quando informa algo.

## Princípios

1. **A cor informa.** Superfícies em cinza; cor só para origem e estado.
2. **A origem está sempre visível.** Toda evidência traz `EtiquetaOrigem`, fonte e página.
3. **Uma ação principal por tela**, em `accent`.
4. **O movimento responde a uma ação** ou mostra progresso real.

## Aparências

Cada pessoa escolhe a aparência em Perfil, com `SeletorAparencia`. As quatro usam os mesmos componentes, textos e medidas; mudam só superfície, sombra, contorno e raio. Vintage muda também as cores e a letra dos títulos.

| Aparência | Raios | Profundidade | Característica |
|---|---|---|---|
| Suave | 14, 24 e 36 px | 6 px | `card` mais clara que `canvas`, sombra leve |
| Relevo (padrão) | 16, 28 e 40 px | 9 px | superfície única, com contorno fino nos controles |
| Relevo puro | 18, 32 e 44 px | 10 px | superfície única, relevo mais profundo |
| Vintage | 12, 16 e 20 px | 6 px | creme, tinta espresso, `accent` verde-petróleo e títulos em Newsreader |

- O tema é `<aparência>-<modo>` em `data-theme`: `suave-claro`, `relevo-escuro`, `puro-claro`.
- Só o que se toca tem relevo: `shadow-raise` em botões e abas, `shadow-raise-lg` em pastas e cartões que abrem algo. O que recebe conteúdo ou está pressionado é rebaixado, com `shadow-inset`.
- Cartões, tabelas, etiquetas e navegação que só agrupam são planos, com contorno `line`.
- A luz vem sempre do alto, à esquerda.
- Manuscrito e PDF ficam em `panel`, sem relevo, em qualquer aparência.
- Sombra nunca é o único limite de um controle: todos têm contorno de 3:1, em qualquer aparência.
- Nunca escreva uma regra para uma aparência dentro de um componente: use os tokens.

## Composição

- Base em preto, branco e cinza; em Vintage, creme e espresso. O impacto vem do contraste entre um painel claro e um escuro, não de cor.
- Um `PainelContraste` por tela, no que a pessoa precisa ver primeiro.
- Organize páginas de apresentação em blocos arredondados de tamanhos diferentes, com `space-12` entre eles.
- Ilustre com desenho de linha fina, ligado ao assunto: folhas, fios, trechos e páginas.
- A seta diagonal indica que algo se abre em outro lugar. Não a use como enfeite.
- Evite rótulos em maiúsculas, numeração decorativa, emojis e texto cinza abaixo do contraste mínimo.

## Textos

- Escreva em português, com verbo que diz o que acontece: "Sincronizar pasta", "Baixar references.bib".
- Use o mesmo nome do início ao fim: quem clica em "Aprovar" vê "Aprovada".
- Erro informa o que houve e o que fazer: "Sem texto legível. Envie uma versão com texto."
- Tela vazia oferece o primeiro passo: "Escolher pasta".
- Só a primeira letra em maiúscula. Sem emoji e sem travessão.
- "Referência" é o registro bibliográfico, "arquivo" é o documento e "citação" é o uso no texto. Não troque um pelo outro.
- O nome é **Alet**, em Inter, peso 500. Ainda não há logotipo: não desenhe um.

## Cores

- Texto em `ink`; apoio em `text-2`. Ambos cumprem 4,5:1 em todas as superfícies e aparências.
- Contorno de campo em `control-line` e de botão em `button-line`. `line` é só decorativa.
- `graphite` representa a pasta da pessoa. `consensus` representa o Consensus e não tem outro uso.
- `positive`, `negative` e `waiting` acompanham sempre um ícone ou uma palavra.
- O modo escuro está definido nas quatro aparências, e foi aprovado em 2026-12-26. O modo Claro continua como padrão.

## Tipografia

- Títulos em Inter, peso 400, grandes e com espaço entre letras reduzido.
- Source Serif 4 é a voz do artigo: só aparece no manuscrito, nas folhas e em trechos literais das fontes.
- Título em dois tons: apoio em `control`, parte principal em `ink`, sempre com 24 px ou mais.
- Interface em Inter, `ui` como padrão. Leitura em `reading`, de 55 a 75 caracteres por linha.
- Trechos `.tex` em `code`.
- Nada abaixo de `caption`. No produto, as fontes são servidas pelo próprio app.

## Espaço e forma

- Use apenas a escala `space-4` a `space-72`.
- `radius-control` em controles, `radius-card` em cartões e `radius-window` em janelas. Em elementos encaixados, o raio externo é o interno mais o espaçamento.
- Deixe `space-24` entre pastas e cartões com relevo, para que as sombras não se encontrem.

## Larguras

| Largura | Comportamento |
|---|---|
| até 480 | uma coluna, `BarraCelular` |
| 481 a 768 | uma coluna larga, `BarraCelular` |
| 769 a 1024 | dois painéis, com fontes em gaveta |
| 1025 a 1440 | três painéis, com fontes recolhíveis |
| acima de 1440 | três painéis abertos |

## Movimento

- 150 ms para foco e seleção, 200 ms para abrir e recolher, 250 ms como limite.
- Entradas em `ease-out`; mudanças de posição em `ease-in-out`.
- Nenhuma ação espera a animação. Com movimento reduzido, a mudança aparece direto.

## Acessibilidade

- Foco visível em toda ação: anel de 2 px em `accent`, afastado 2 px.
- Toda ação funciona por teclado, e nada depende só do mouse.
- Botões e campos com 44 px de altura; nenhum alvo abaixo de 24 px.
- As razões estão em [08. Evidências](https://github.com/ayslans/alet-ai/blob/main/docs/product/08-evidencias.md).

## Ícones

[Onyx](https://github.com/SchwarzIT/onyx/tree/main/packages/icons), da Schwarz Digits, pacote `@sit-onyx/icons` 1.14.0, em 20 px na interface e 24 px em botões circulares e na barra do celular. O ícone herda a cor do texto. Ícone sem texto exige nome acessível.

Os ícones seguem a licença [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), e não a licença MIT do projeto. A seta diagonal é a seta reta do conjunto, girada em 45 graus.

## Entrega de cada componente

- **Entrega 1:** Botao, Campo, Abas, NavegacaoLateral, BarraCelular, Paginacao, Pasta, Sincronizacao, LinhaArquivo, EstadoReferencia, EtiquetaOrigem, BarraFiltros, PainelContraste e SeletorAparencia.
- **Entrega 2:** BarraEditor.
- **Entrega 3:** CampoTarefa, EtapasCoautor e CartaoProposta.

### Catálogo

| Componente | Para que serve |
|---|---|
| [Abas](components/Abas/README.md) | Alterna entre visões do mesmo conteúdo, como Arquivos e Referências. |
| [BarraCelular](components/BarraCelular/README.md) | Navegação inferior até 768 px de largura. |
| [BarraEditor](components/BarraEditor/README.md) | Formatação acima do manuscrito e ações de escrita em uma barra escura abaixo. |
| [BarraFiltros](components/BarraFiltros/README.md) | Busca, filtros e modo de exibição de arquivos e referências em uma única barra. |
| [Botao](components/Botao/README.md) | Botão de ação, com uma única versão principal por tela. |
| [Campo](components/Campo/README.md) | Campo de texto com rótulo sempre visível. |
| [CampoTarefa](components/CampoTarefa/README.md) | Campo principal do Início, com as referências em folhas empilhadas. |
| [CartaoProposta](components/CartaoProposta/README.md) | Mudança proposta pelo coautor, com texto anterior, texto novo e evidências. |
| [EstadoReferencia](components/EstadoReferencia/README.md) | Estado de conferência de uma referência bibliográfica. |
| [EtapasCoautor](components/EtapasCoautor/README.md) | Mostra o que o coautor está fazendo, uma etapa por cartão. |
| [EtiquetaOrigem](components/EtiquetaOrigem/README.md) | Indica de onde veio uma informação: da pasta da pessoa ou do Consensus. |
| [LinhaArquivo](components/LinhaArquivo/README.md) | Linha com o arquivo, a referência gerada e o estado do processamento. |
| [NavegacaoLateral](components/NavegacaoLateral/README.md) | Navegação principal no computador, aberta ou recolhida em ícones. |
| [Paginacao](components/Paginacao/README.md) | Paginação numerada para listas longas de arquivos e referências. |
| [PainelContraste](components/PainelContraste/README.md) | Dois painéis em uma moldura: o claro explica, o escuro mostra o resultado. |
| [Pasta](components/Pasta/README.md) | Pasta do acervo, que se abre e mostra as folhas ao passar o mouse ou receber foco. |
| [SeletorAparencia](components/SeletorAparencia/README.md) | Permite que cada pessoa escolha a aparência do Alet: Suave, Relevo, Relevo puro ou Vintage. |
| [Sincronizacao](components/Sincronizacao/README.md) | Área de sincronização, com progresso integrado e contagem real. |

Os dados nos exemplos são fictícios.
