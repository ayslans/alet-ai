# Alet, copiloto científico em LaTeX: design

Data: 2026-12-26. Revisão 3: estrutura de pastas do guia do usuário. Situação: aprovado em 2026-12-26.

O detalhamento para o trabalho do dia a dia está em [`docs/product/`](../../product/README.md). Para o design system, vale [`06-design-system.md`](../../product/06-design-system.md).

Marcação usada: **[usuário]** é decisão do usuário; **[proposta]** é escolha de quem escreveu o design, com o motivo, e pode ser corrigida.

## 1. Intenção

Um app web em que o pesquisador reúne suas referências, escreve o artigo em LaTeX com agentes e lê o PDF atualizado ao lado. O trabalho pode seguir um percurso por etapas, da pesquisa à exportação, que só avança com a aprovação da pessoa **[usuário]**. O agente usa primeiro a pasta de referências da pessoa e recorre ao Consensus quando falta literatura.

O motivo é acelerar a escrita sem perder a confiança em cada citação (leitura nossa, apresentada ao usuário e não corrigida).

O Alet substitui a ideia de usar o Open WebUI como front **[usuário]** e é construído neste repositório.

### Sucesso
- A pessoa sincroniza a pasta e obtém um `references.bib` conferido, sem editar BibTeX à mão nos casos comuns.
- Toda citação inserida pelo agente mostra o trecho da fonte que a sustenta.
- Nenhuma mudança do agente entra no texto sem aprovação, e toda mudança pode ser desfeita.

### Fora do escopo
- Edição simultânea do mesmo manuscrito por várias pessoas e pastas de equipe. Cada pessoa tem o próprio conhecimento **[usuário]**.
- Cadastro aberto, cobrança e planos.
- Edição do `.tex` no celular **[proposta]**.
- OCR de PDFs digitalizados **[proposta]**.
- Contornar detectores de texto de IA. O refino editorial busca clareza e a voz da pessoa, e o uso de IA é declarado **[usuário]**.
- Modelos de IA locais: trechos dos documentos seguem para a OpenAI, como hoje.
- Endereço público, certificado e hospedagem. O app é entregue escutando em `127.0.0.1`; expor é tarefa de implantação, com HTTPS na frente.

### O que seria um fracasso
- Uma citação com chave válida que a fonte não sustenta, apresentada como confiável.
- Uma pessoa ver documento, manuscrito ou conversa de outra.
- Campo bibliográfico, dado ou resultado inventado pelo modelo.
- Um texto que avança de etapa sem a pessoa ter decidido.

## 2. Público e limites

- Até 50 pessoas **[usuário]**.
- Servidor compartilhado, acesso pelo navegador, com login **[proposta apresentada ao usuário, sem objeção]**.
- Isolamento entre usuários garantido por RLS. Quem administra o banco ou o Airflow consegue ler trechos; a interface informa isso na página de conhecimento.

## 3. Abordagens consideradas

| Decisão | Opções | Escolha e motivo |
|---|---|---|
| Front | Open WebUI com página própria; fork do Open WebUI; app próprio em Next.js | App próprio **[usuário]**. Editor, diff e PDF em três painéis não cabem bem no Open WebUI. |
| Pastas | Manter `api/` e criar `web/`; adotar `frontend/` e `backend/` do guia | Guia do usuário **[usuário]**, com a regra de dependência da Clean Architecture preservada. O custo é mover a API atual. |
| Onde construir | Substituir o front planejado aqui; produto separado | Neste repositório **[usuário]**. Reaproveita busca híbrida, trechos com página, agente e ingestão. |
| Onde rodar | Servidor compartilhado; instalação em cada computador | Servidor **[proposta]**. Uma versão para manter e nada para instalar. O custo é sincronizar a pasta só com o app aberto, em vez do `watchdog` da especificação original. |
| Consensus | MCP e REST; só REST | Só REST no início **[proposta]**. Cobre as cinco ferramentas previstas; duas integrações para o mesmo fim dobrariam a manutenção. |
| Compilador | `tectonic`; `latexmk` com TeX Live fixo | `latexmk` **[proposta]**. ABNT usa `biblatex` e `biber`, e há incompatibilidade de versões em aberto no Tectonic (issue 1267). |
| Geração do `.tex` | PyLaTeX; Jinja2 com um arquivo por seção | Jinja2 **[proposta]**. Os templates são classes LaTeX prontas; o controle necessário é por seção. |
| Método científico por etapas | Usar os prompts da Academic Research Skills (ARS); escrever prompts próprios a partir do método | Prompts próprios **[usuário]**. A ARS é CC BY-NC 4.0, o que impediria uso comercial e conflitaria com a licença MIT deste repositório. |
| Refino editorial | Adaptar o Humanizer; criar do zero | Adaptar **[proposta]**. A licença é MIT e exige manter o aviso. Os padrões precisam de versão em português. |
| Atualização do PDF | WebSocket; SSE | SSE **[proposta]**. O fluxo é só do servidor para a tela, e a API já usa SSE. |

## 4. Entregas

São projetos sucessivos. Este documento fixa a visão e as regras comuns e detalha a **Entrega 1**. As demais recebem um design curto próprio antes de começar.

1. **Conhecimento:** login, design system, página de conhecimento, sincronização da pasta, indexação e `references.bib` conferido.
2. **Manuscrito:** templates, editor por seção, compilação isolada, PDF, histórico e exportação.
3. **Coautor:** agente que propõe mudanças com diff e evidências, verificação de citações e limite de uso por pessoa.
4. **Consensus:** busca, importação de referências, texto completo, grafo de citações e pesquisas longas.
5. **Percurso:** etapas, aprovações, planejamento guiado e verificação de integridade do manuscrito.
6. **Revisão por pares simulada:** pareceres, plano de revisão, carta-resposta e nova checagem.
7. **Finalização:** refino editorial com a voz da pessoa, verificação final, declaração de uso de IA e CRediT.

A revisão sistemática com PRISMA fica para depois da Entrega 7, com design próprio **[proposta]**: exige protocolo, triagem e registro de exclusões, um fluxo diferente do percurso do artigo.

## 5. Regras comuns a todas as entregas

### Arquitetura
- `frontend/`: Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, ícones Onyx (`@sit-onyx/icons`), React Hook Form com Zod, TanStack Query e Zustand **[usuário]**. Zustand guarda só estado de tela; dados do servidor ficam no TanStack Query.
- Three.js com React Three Fiber entra apenas na Entrega 4, no grafo de citações, carregado sob demanda e com lista equivalente **[proposta]**.
- `backend/`: a API FastAPI atual, hoje em `api/`.
- `airflow/`: continua responsável por extrair, dividir e indexar.
- `frontend/` ganha imagem própria e serviço no Compose. O navegador fala só com ele, que repassa `/api/*` para a API; assim a sessão usa um único endereço.

### Estrutura de pastas
Segue o guia de pastas fornecido pelo usuário **[usuário]**. O guia foi escrito para React com Vite e Node com Express; abaixo está a versão para Next.js e FastAPI.

```
frontend/
  public/            images/, icons/, favicon.ico
  src/
    app/             páginas e rotas (no guia: pages/, routes/, App.jsx, main.jsx)
    assets/          fontes, estilos
    components/
      common/        próprios do app: pasta, etiqueta de origem, cartão de diff
      ui/            shadcn/ui
      layout/        barra lateral, painéis, barra do celular
    hooks/
    context/         providers do React
    services/        chamadas à API (api.ts)
    store/           Zustand
    utils/
  .env.example  package.json  next.config.ts

backend/
  src/
    config/          settings.py, db.py
    routes/          endereços e dependências de cada rota
    controllers/     recebem a requisição, chamam um serviço e montam a resposta
    middleware/      sessão, origem, limite de tentativas, erros
    validations/     schemas Pydantic
    services/        regras de negócio e agentes
      prompts/
      adapters/      PostgreSQL, MinIO, OpenAI, Airflow, Crossref, Consensus
    models/          entities.py, ports.py
    utils/
    app.py           montagem da aplicação e das dependências
    server.py        ponto de entrada
  tests/
  .env.example  pyproject.toml  Dockerfile

airflow/  infra/  scripts/  docs/     sem mudança
```

Diferenças em relação ao guia, com o motivo:

| No guia | Aqui | Motivo |
|---|---|---|
| `pages/`, `routes/`, `App.jsx`, `main.jsx` | `src/app/` | O App Router define páginas e rotas por pasta. Uma pasta `src/pages/` seria tratada pelo Next.js como rotas do roteador antigo. |
| `vite.config.js` | `next.config.ts` | O projeto usa Next.js. |
| `backend/package.json` | `pyproject.toml` | O backend é Python. |
| `uploads/` | não existe | Arquivos ficam no MinIO, isolados por pessoa, nunca no disco da API. |
| `.env` em cada pasta | um `.env` na raiz | Banco, Airflow e API compartilham valores. O Compose entrega a cada serviço só as variáveis dele. Cada pasta tem um `.env.example` com as suas. |

**Clean Architecture continua valendo como regra de dependência**, agora com os nomes do guia:

| Hoje | Passa a ser |
|---|---|
| `domain/` | `models/` |
| `application/` | `services/` |
| `infrastructure/` | `services/adapters/`, `config/` |
| `interfaces/http/` | `routes/`, `controllers/`, `middleware/`, `validations/`, `app.py` |

- `models/` não importa nenhuma outra camada nem faz entrada e saída.
- `services/` depende só de `models/` e `utils/`; nunca de `services/adapters/`, `controllers/` ou FastAPI.
- `services/adapters/` implementa as interfaces de `models/ports.py`. Só `app.py` cria adapters e os entrega aos serviços.
- `controllers/` não contém regra de negócio nem SQL.
- Um teste percorre os imports e falha se alguma dessas regras for quebrada.
- Pastas só são criadas quando têm conteúdo.

**Migração:** é a primeira tarefa da Entrega 1, em commit separado, com `git mv` e sem mudar comportamento. Os contratos HTTP e os nomes dos serviços no Compose ficam iguais. Alcança Dockerfile, Compose, Makefile, GitHub Actions, Jenkins, Dependabot, configuração do Ruff, `CLAUDE.md`, `AGENTS.md`, `README.md` e `docs/architecture/pipeline.md`. Remove do Git a pasta gerada `vtx_rag_api.egg-info`. Termina com os testes atuais, o build das imagens e o E2E passando.

### Identidade
- Contas criadas por um administrador por linha de comando (`make user-add`), com senha provisória trocada no primeiro acesso **[proposta]**. Não há cadastro aberto nem recuperação por e-mail; o administrador redefine a senha.
- Senha com Argon2id. Sessão opaca no banco, guardada como hash, em cookie `HttpOnly`, `Secure`, `SameSite=Lax`, com validade de 14 dias. Tentativas de login limitadas por conta e por endereço.
- Requisições que alteram dados exigem `Origin` igual ao endereço configurado do app.
- `tenant_id` é o id da conta, sempre derivado da sessão. O navegador nunca o envia.
- As rotas atuais com `X-Tenant-ID` confiam no cabeçalho, e `X-Tenant-ID: all` alcança todos os tenants na ingestão. Elas continuam para operação e testes, mas **o `frontend` não as repassa**: há uma lista explícita de rotas permitidas, e as rotas novas ignoram esse cabeçalho. Elas usam uma dependência própria, `require_user`; a regra do `CLAUDE.md` que exige `require_tenant` em todo endpoint é atualizada na mesma entrega.

### Dados
- Toda tabela nova com `tenant_id` tem RLS `ENABLE` e `FORCE`, e toda consulta define `app.current_tenant` antes. Tabelas de conta e sessão não têm RLS por tenant, porque são lidas antes de o tenant existir; ficam acessíveis só pelo repositório de identidade.
- Mudanças de banco em `infra/postgres/migrations/`, idempotentes.
- Exclusão de conta (`make user-delete`, desde a Entrega 1) remove arquivos, documentos, referências, sessões, conversas e, depois, manuscritos. O histórico de ingestão é append-only e guarda caminhos de arquivos; por isso ele é mantido, mas anonimizado: conta e caminho viram identificadores aleatórios **[proposta]**. É uma operação de administrador, fora da API.

### Confiança nas citações
- O modelo nunca preenche campo bibliográfico. Campos vêm de `.bib`, Crossref, Consensus ou da pessoa.
- Só referência **confirmada** pode ser citada.
- Cada citação do agente guarda a referência, a página e o trecho literal que a sustenta.
- A **prévia sempre compila**, com as citações pendentes marcadas. O bloqueio vale na passagem de etapa e na exportação final **[proposta]**. A pessoa pode exportar um rascunho a qualquer momento, identificado como rascunho.

| Verificação | Como | Resultado |
|---|---|---|
| Chave existe no `references.bib` | código | bloqueia |
| Trecho existe na fonte e na página indicada | código | bloqueia |
| Artigo retratado | Crossref, pelo DOI | bloqueia |
| Citação sem página ou trecho | código | bloqueia |
| A fonte sustenta a afirmação | modelo | bloqueia, mas a pessoa pode liberar com justificativa registrada **[proposta]** |

- A última linha é julgamento, sujeito a erro. Antes de bloquear, precisa ser medida em um conjunto de exemplos anotados em `evals/`, com taxa de acerto registrada; até lá, só avisa.
- Citação escrita à mão pela pessoa segue as mesmas regras; o app ajuda a localizar o trecho.
- A busca do Consensus não documenta aviso de retratação; por isso a consulta é no Crossref. Sem DOI, a interface mostra "Retratação não verificada", o que não bloqueia.

### Procedência
- Cada referência mantém um registro: arquivo e hash, DOI, origem de cada campo, data das consultas, quem confirmou e quando a retratação foi verificada. Nas entregas seguintes, soma as afirmações que a citam e as justificativas de liberação.
- A pessoa vê esse registro no detalhe da referência desde a Entrega 1 e o recebe no pacote de exportação.

### Agentes
- Texto de PDFs, do Consensus ou colado para edição é **dado, nunca instrução**. Chega ao modelo delimitado e identificado, e quem lê esse texto não tem ferramenta que altere o manuscrito sem aprovação. Uma ordem encontrada no texto é mostrada à pessoa como achado.
- Prompts ficam versionados em `backend/src/services/prompts/`, escritos para este projeto. Quem constrói trabalha a partir deste documento e **não copia nem traduz textos, esquemas ou scripts da ARS**. O README credita a ARS como inspiração do método.
- Trechos adaptados do Humanizer mantêm o aviso MIT em `THIRD_PARTY_NOTICES.md`.
- O uso de tokens é registrado por conta e etapa. Etapas caras mostram a estimativa antes de começar.

### Padrão ABNT
- Citação indireta leva autoria e ano. Página aparece só em citação direta **[usuário, padrão pessoal já adotado]**.
- Base `abntex2` com `biblatex-abnt` e os ajustes para a NBR 10520:2023 já usados pelo usuário.

## 6. Design system

Baseado nas referências visuais do usuário e nas telas aprovadas (Início, Manuscrito, Conhecimento e Celular), guardadas em [`assets/2026-12-26-copilot-screens.html`](assets/2026-12-26-copilot-screens.html). Elas definem o layout; nomes, números e citações ali são fictícios. A página inicial, aprovada depois, está em [`assets/2026-12-26-alet-home.html`](assets/2026-12-26-alet-home.html). Onde divergirem deste documento, vale o documento.

> **Atualização:** a pessoa passou a escolher entre quatro aparências, Suave, Relevo, Relevo puro e Vintage. Cores, raios, sombras e altura de botão vigentes estão em [06. Design system](../../product/06-design-system.md), que prevalece sobre os valores abaixo.

### Princípios
1. A interface é neutra; a cor só aparece quando informa algo.
2. A origem de cada informação está sempre visível.
3. Uma ação principal por tela.

### Cores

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

O tema segue o sistema e pode ser trocado no menu do perfil. Os valores escuros são **[proposta]**: a Entrega 1 usa tokens desde o início, mas a troca de tema só é liberada depois que o usuário aprovar as telas escuras. Isso não bloqueia o restante da entrega. Texto cumpre contraste de 4,5:1, e contornos de controle, 3:1. Estado nunca depende só da cor: há sempre ícone ou palavra.

### Tipografia
- Títulos: Source Serif 4, peso 400, com itálico para ênfase. Interface: Inter, pesos 400, 500 e 600. Código: fonte monoespaçada do sistema.
- Escala em px: 12, 14, 16, 20, 24, 32, 56. Texto de interface em 14, leitura em 16, nunca abaixo de 12.
- Fontes e ícones são servidos pelo próprio app.

### Medidas
- Espaços: 4, 8, 12, 16, 24, 32, 48, 72.
- Raios: 8 em controles, 16 em cartões, 24 em janelas. Em elementos encaixados, raio externo é o interno mais o espaçamento.
- Botões: 36 de altura, 44 em tela de toque. Só texto: 16 de cada lado. Com ícone à esquerda: 12 à esquerda e 16 à direita, 4 entre ícone e texto; com ícone à direita, o inverso.
- Botão circular: 40 no computador e 52 na barra do celular, com ícone de 24.
- Barra do celular: 72 de altura, cinco colunas iguais, ícone 24, texto 12.

### Larguras
| Largura | Comportamento |
|---|---|
| até 480 | uma coluna, barra inferior |
| 481 a 768 | uma coluna larga, barra inferior |
| 769 a 1024 | dois painéis, com fontes em gaveta |
| 1025 a 1440 | três painéis, com fontes recolhíveis |
| acima de 1440 | três painéis abertos |

### Componentes
Os do shadcn/ui, com estes tokens. Próprios do app: campo de tarefa com folhas empilhadas, pasta, árvore com contagem, etiqueta de origem (`Minha pasta`, `Consensus`), linha de arquivo com estado, cartão de diff com evidências, visor de PDF e paginação numerada.

Toda ação funciona por teclado, com foco visível. Animações respeitam a preferência de movimento reduzido. Textos em português, com verbo que diz o que acontece.

## 7. Entrega 1: Conhecimento

### O que a pessoa vê
1. Entra com e-mail e senha.
2. No Início, sem pasta, a ação é "Escolher pasta". Com pasta, vê o número de referências. O campo de tarefa e a página de manuscritos só aparecem nas Entregas 2 e 3; nada inativo é mostrado.
3. Em Conhecimento, escolhe a pasta do computador. O app compara e resume: "12 novos, 2 alterados, 1 removido". Remoções pedem confirmação e listam os arquivos.
4. Acompanha cada arquivo: **Enviando, Na fila, Indexando, Disponível, Falhou**. Falha traz motivo e o que fazer.
5. Na aba Referências, confere cada entrada: **Confirmada, Conferir, Incompleta** ou **Retratada**. Corrige campos, aceita ou recusa sugestões.
6. Baixa o `references.bib`.

### Sincronização
- A pasta do computador é a fonte da verdade. A cópia fica em `<tenant_id>/conhecimento/<caminho relativo>` no MinIO.
- Chrome e Edge: a pasta escolhida é lembrada, e o app verifica mudanças ao abrir, ao voltar para a aba e no botão "Sincronizar pasta". Outros navegadores: a pessoa seleciona a pasta de novo.
- O navegador calcula SHA-256 e envia a lista; o servidor devolve o que enviar, mover e remover. O hash é recalculado no servidor.
- Aceita `.pdf`, `.txt`, `.md` e `.bib`. Limites: 50 MB por arquivo, 1.000 arquivos e 2 GB por pessoa **[proposta]**. Arquivos ocultos e outros formatos são ignorados e contados no resumo.
- Caminhos são normalizados e recusados se saírem da pasta. O tipo é conferido pelo conteúdo, não só pela extensão.
- Uma sincronização interrompida pode ser repetida sem duplicar nada. Seleção vazia nunca é tratada como "remover tudo".
- Há uma pasta por conta **[proposta]**. Se a pasta escolhida tiver outro nome, ou se o plano remover mais de 20 arquivos ou mais de 30% do acervo, o app avisa que pode ser a pasta errada e exige uma confirmação separada, com a quantidade digitada.
- Em cada remoção, a pessoa pode escolher "Manter no app". A escolha é lembrada até o arquivo voltar à pasta ou ser excluído na tela. Isso também permite usar um segundo computador com uma cópia parcial.

Casos que a ingestão atual não cobre e passam a ser cobertos:

| Caso | Comportamento |
|---|---|
| Arquivo removido | Sai do MinIO, da busca e da lista. A referência permanece, marcada "sem arquivo", porque pode já estar em uso; a pessoa pode excluí-la. |
| Arquivo movido ou renomeado | Atualiza o caminho em todos os lugares que o guardam (objeto no MinIO, `source_uri`, `filename`, `metadata.key` e o `filename` de cada trecho, usado nas citações), sem gerar embeddings de novo. |
| Dois arquivos iguais | Um só documento indexado; o segundo aparece como "Igual a X". Remover um mantém o outro disponível. |
| Arquivo alterado que ficou sem texto | A versão antiga sai da busca e o estado vira Falhou. |
| Arquivo alterado que ficou igual a outro | A versão antiga sai da busca e o arquivo aparece como "Igual a X". |

### Indexação
- A tabela `knowledge_files` guarda, por pessoa e caminho: hash, tamanho, estado, motivo da falha, documento e referência ligados. A API cria o registro, e o pipeline atualiza o estado.
- A DAG `rag_document_ingestion` passa a aceitar várias execuções ao mesmo tempo, com no máximo uma por pessoa. Pedido feito durante uma execução é atendido ao fim dela. O mecanismo fica a cargo de quem constrói.
- Execuções com tenant `all` ignoram `conhecimento/`. Esses arquivos só são indexados pelo pedido da própria conta.
- Se uma execução morrer, nenhum arquivo pode ficar preso em Indexando: após 15 minutos sem progresso, vira Falhou com opção de tentar de novo.
- A cópia por hash já existente é mantida, para não pagar embeddings duas vezes.
- Documentos em `conhecimento/` **não passam pela curadoria nem pela revisão humana** **[proposta apresentada ao usuário, sem objeção]**. Assim o texto não vai para a tela de um operador. O filtro fica na emissão do evento de indexação, e os documentos dos demais tenants seguem como hoje.
- A busca filtra por pessoa depois do índice vetorial. Com muitos tenants, isso pode devolver menos resultados que o pedido. A entrega inclui um teste com 50 tenants e o ajuste necessário no pgvector (varredura iterativa, que exige pgvector 0.8 ou mais recente; a imagem atual não tem versão fixa e deve passar a ter) para devolver `top_k` sempre que houver trechos suficientes.

### Referências
Toda referência nasce com o registro de procedência descrito na seção 5.

Ordem de identificação de cada PDF:
1. Entrada de um `.bib` da pasta, ligada por DOI, pelo campo `file` ou por título idêntico após normalização. Fica **Confirmada** se tiver os campos obrigatórios do tipo, porque é um registro da própria pessoa; se não, **Incompleta**. Com DOI, os dados são comparados ao Crossref, e divergência de título, autoria ou ano leva a **Conferir**.
2. DOI nos metadados ou nas duas primeiras páginas, consultado no Crossref. Fica **Confirmada** só se o título devolvido também aparecer nessas páginas, porque o DOI encontrado pode ser de outro trabalho citado. Se não, **Conferir**.
3. Sem DOI, busca por título no Crossref. O resultado é só sugestão, sempre **Conferir**.
4. Sem resultado, a pessoa preenche. **Incompleta** até ter os campos obrigatórios.

Regras:
- `.txt` e `.md` são conhecimento, mas não geram referência automaticamente; a pessoa pode criar uma.
- Entradas de `.bib` sem arquivo correspondente também entram na lista.
- Duplicatas são unidas por DOI. Títulos iguais sem DOI geram sugestão de união, nunca união automática.
- Correção da pessoa prevalece e não é sobrescrita por sincronizações futuras. Se o `.bib` mudar, só os campos que ela não corrigiu são atualizados.
- Entrada retirada do `.bib`, ou `.bib` removido, não apaga a referência: ela fica marcada "fora do .bib" e pode ser excluída pela pessoa.
- A chave é a do `.bib`; nas demais, primeiro autor, ano e letra de desempate (`lima2023`, `lima2023a`).
- Conflitos de chave **[proposta]**: se o `.bib` chegar depois do PDF, a chave dele substitui a gerada, e a anterior continua válida como sinônimo. Duas chaves para o mesmo DOI viram uma referência, com a primeira como principal e a outra como sinônimo. A mesma chave em obras diferentes recebe letra de desempate na segunda, e ambas ficam em **Conferir**. A partir da Entrega 2, a chave de uma referência já citada não muda.
- Campos obrigatórios por tipo seguem o que o `biblatex-abnt` precisa para compor a referência.
- O `references.bib` é gerado do banco a cada download, em UTF-8 e formato `biblatex`, e contém só entradas confirmadas. A tela informa quantas ficaram de fora.
- Retratação é consultada no Crossref ao confirmar e de novo a cada 30 dias. O campo exato da resposta deve ser verificado na documentação durante o planejamento.
- Crossref fora do ar não impede a indexação: a referência fica **Conferir** e é consultada depois. Respostas ficam em cache no banco. Nenhum dado da pessoa é enviado, só DOI ou título.

### Contrato HTTP (sob `/v1`, com sessão)

| Rota | Função |
|---|---|
| `POST /v1/auth/login`, `POST /v1/auth/logout`, `GET /v1/auth/me`, `POST /v1/auth/password` | conta |
| `POST /v1/knowledge/sync` | recebe a lista, guarda e devolve o plano, sem alterar arquivos nem referências |
| `PUT /v1/knowledge/files` | envia um arquivo |
| `POST /v1/knowledge/sync/{id}/apply` | aplica movimentos e remoções confirmadas e pede a indexação |
| `GET /v1/knowledge/files` | lista paginada, com estado e filtro por pasta |
| `POST /v1/knowledge/files/{id}/retry` | tenta de novo |
| `GET`, `POST`, `PATCH`, `DELETE /v1/references` | lista e edição |
| `POST /v1/references/{id}/confirm`, `POST /v1/references/merge` | conferência |
| `GET /v1/references.bib` | download |

A tela atualiza estados por consulta a cada 3 segundos enquanto houver arquivo em andamento **[proposta]**. A API acessa o MinIO com credencial própria, limitada ao bucket, nunca a de administrador. Hoje o serviço `api` recebe o `.env` inteiro no Compose, com as credenciais de administrador do MinIO e do PostgreSQL; a entrega troca isso por uma lista explícita de variáveis.

### Testes
- **Unitários:** plano de sincronização (novo, alterado, movido, removido, igual, seleção vazia), caminhos maliciosos, chaves, união, estados das referências, serialização BibTeX com acentos e caracteres especiais.
- **Exclusão de conta:** nada da pessoa resta no MinIO nem no banco, e o histórico fica anônimo.
- **Segurança:** uma pessoa não lê nem altera arquivo, referência ou busca de outra; o `frontend` não repassa rotas com `X-Tenant-ID`; sessão expirada; limite de login.
- **Front:** Vitest nos componentes próprios e Playwright no fluxo de entrar, sincronizar, conferir e baixar.
- **E2E:** novas checagens em `scripts/test_e2e_stack.py`. As nove atuais continuam passando.
- Crossref e OpenAI sempre com cliente falso nos testes unitários.

O CI ganha lint, tipos e testes do `frontend`, por alvos no Makefile chamados pelo GitHub Actions e pelo Jenkins. `CLAUDE.md`, `README.md` e `docs/architecture/pipeline.md` são atualizados na mesma entrega.

### Pronto quando
Uma conta nova sincroniza uma pasta com PDFs, um `.bib` e uma nota; vê todos os estados chegarem ao fim; confere as referências; baixa um `references.bib` que o `biber` aceita sem erro; renomeia e remove arquivos e vê o resultado correto; e uma segunda conta não enxerga nada disso.

## 8. Direção das próximas entregas

### Entrega 2: Manuscrito
- Um repositório Git por manuscrito, com um `.tex` por seção. Cada alteração salva ou aprovada vira um commit, e a tela permite voltar a qualquer versão.
- Primeiro template: ABNT. Depois IEEE, Elsevier e Springer, conferindo a licença de redistribuição de cada classe.
- Compilação em serviço separado, com TeX Live fixo, sem rede, sem root, sistema de arquivos somente leitura fora da área de trabalho, sem `shell-escape`, leitura restrita à pasta do projeto e limites de tempo, memória e processos. O serviço não recebe o socket do Docker.
- Compilação após 1,5 segundo sem edição; pedidos antigos são descartados. Com erro, o último PDF válido permanece na tela e o log aparece filtrado.
- Exportação em `.pdf` e `.zip` com fontes, figuras, classes e só as referências citadas.

### Entrega 3: Coautor
- LangGraph, com as ferramentas `search_local_references`, `get_document_structure`, `upsert_section`, `apply_latex_patch`, `add_bibtex_entry`, `compile_latex` e `run_claim_alignment_audit`.
- `upsert_section` e `apply_latex_patch` criam uma **proposta**, com diff e evidências. Só a aprovação da pessoa altera o manuscrito. Se a seção mudou depois da proposta, ela precisa ser refeita.
- `add_bibtex_entry` só aceita dados vindos de uma fonte verificável, nunca texto gerado pelo modelo.
- Erro de compilação causado por uma proposta volta ao agente no máximo duas vezes; depois é mostrado à pessoa.
- Limite mensal de tokens por pessoa, definido pelo administrador. Ao atingi-lo, o editor, a compilação e a exportação continuam funcionando.
- A busca lexical hoje usa só português. Como boa parte da literatura está em inglês, esta entrega cobre os dois idiomas.

### Entrega 4: Consensus
- Ferramentas `consensus_search`, `consensus_citation_graph`, `consensus_full_text`, `consensus_research_thread` e `consensus_import_to_bib`.
- Chave só na API. Cache no PostgreSQL. Limite de uma requisição por segundo respeitado por fila. Em `429`, espera e aviso; sem cota, o app segue só com a pasta.
- Pesquisas `high` e `max` e extrações em lote pedem confirmação. Grafo, texto completo e esses níveis exigem plano pago.
- **Antes de começar:** ler os termos de uso do Consensus, que não foi possível consultar, e confirmar se permitem cache e o uso de uma chave por várias pessoas. Se não permitirem, cada pessoa conecta a própria conta.

### Entrega 5: Percurso

| Etapa | O que a pessoa recebe | O que ela decide |
|---|---|---|
| 1. Pesquisa | pergunta, método proposto e conjunto inicial de referências | aprova os três |
| 2. Escrita | estrutura detalhada; depois, as seções | aprova a estrutura antes da redação e cada seção |
| 2.5 Integridade | relatório de verificação | corrige, ou libera com justificativa o que é julgamento |
| 3. Revisão por pares | pareceres e plano de revisão | escolhe o que acatar |
| 4. Revisão | mudanças em diff e carta-resposta | congela o conteúdo |
| 4.5 Integridade final | refino editorial, se quiser, e nova verificação | aprova a versão final |
| 5. Finalização | PDF, pacote e declarações | exporta |

- O percurso é **opcional**: a pessoa pode entrar em qualquer etapa com um texto pronto, ou só pedir ajuda em uma seção **[proposta]**.
- O estado do percurso é explícito e persistido. Sair e voltar dias depois retoma do mesmo ponto. Aprovação é sempre uma ação da pessoa na tela, nunca interpretação de uma mensagem do chat.
- Voltar a uma etapa é permitido. Mudar conteúdo já verificado invalida só as verificações afetadas.
- Planejamento guiado: conversa que faz perguntas para refinar o problema de pesquisa, comparação de artigos por motivo, método e achados, e revisão narrativa.
- A verificação de integridade cobre: citações (tabela da seção 5); resultado sem dado que o sustente; método descrito e não informado pela pessoa; números que divergem entre seções; termos técnicos distorcidos; conclusão mais forte que a evidência; e literatura contrária ignorada. As que dependem do modelo seguem a regra de julgamento.
- Resultados e métodos do estudo da pessoa vêm dela. Se faltarem, o agente pergunta e deixa uma marca visível no texto.
- Até três ciclos de correção automática por verificação; depois, a decisão é da pessoa.
- A barra do percurso entra no topo do Manuscrito e será mostrada ao usuário antes de ser construída.

### Entrega 6: Revisão por pares simulada
- Cinco pareceres separados: adequação à revista, domínio, método, perspectiva externa e contraponto. Uma preparação identifica a área e ajusta os papéis; uma síntese editorial reúne os pontos e sugere aceitar, revisão menor, revisão maior ou rejeitar.
- Cada parecer é gerado sem ver os demais. Como usam o mesmo modelo, podem errar juntos: a tela diz que é uma simulação e não prevê a decisão da revista.
- A síntese preserva divergências, em vez de escondê-las em uma média.
- O plano de revisão vira lista de tarefas. Cada item é acatado, recusado com motivo ou adiado.
- A carta-resposta aponta a mudança feita para cada item, e o app confere se todos foram respondidos e se a mudança existe no texto. A nova checagem é opcional.

### Entrega 7: Finalização
- **Refino editorial:** opcional e por seção, em português e inglês. Marca os padrões, reescreve, confere e entrega como diff. Os 26 padrões e suas seis categorias partem do Humanizer; os exemplos em português são escritos e testados neste projeto.
- **Voz:** a pessoa pode fornecer de dois a três parágrafos próprios. A amostra é privada, usada só para ela e pode ser apagada.
- **Fidelidade:** código compara citações, números, datas e siglas antes e depois, e descarta a reescrita se algo mudar. Nomes e sentido das afirmações passam por conferência do modelo, e a decisão final é da pessoa no diff.
- O refino acontece **antes** da verificação final, para que nenhuma mudança escape dela.
- **Declaração de uso de IA:** montada a partir do que foi de fato usado. As regras de cada revista guardam endereço e data da consulta, porque mudam; a pessoa revisa o texto antes de exportar.
- **CRediT:** a pessoa informa os papéis de cada autor. IA nunca aparece como autora.
- Exportação final em `.pdf` e `.zip`, com registro de procedência e declarações.

## 9. Riscos

| Risco | Resposta |
|---|---|
| Custo da OpenAI com 50 pessoas | Na Entrega 1, os limites de arquivos por pessoa contêm o gasto com embeddings, e o uso de tokens é registrado por conta. O limite mensal em tokens entra na Entrega 3, quando o agente passa a ser o maior custo. |
| Front do zero amplia o escopo | Entregas pequenas, cada uma utilizável sozinha. |
| Metadados errados em PDFs antigos | Dados extraídos do PDF só são confirmados sozinhos com dupla checagem de DOI e título. Os demais vão para Conferir. |
| Custo por artigo com vários agentes | A ARS estima de US$ 4 a 6 por percurso completo nos modelos que usa. Medir com o nosso, mostrar estimativa e aplicar o limite por pessoa. |
| Verificação automática passar falsa segurança | Relatório separa o que o código conferiu, o que o modelo julgou e o que não foi verificado. |
| Licença da ARS | Prompts e código próprios, revisão de cada mudança com esse critério e crédito no README. |
| `.tex` malicioso | Compilador isolado, sem rede e sem segredos. |

## 10. A cargo de quem constrói

Nomes internos, organização de componentes, biblioteca do editor `.tex`, mecanismo de fila por pessoa, versões exatas (fixadas), algoritmo de normalização de títulos e detalhes visuais não definidos aqui. O app se chama **Alet** **[usuário]**; mantenha o nome em um único ponto de configuração.
