# 07. Arquitetura

Descreve a arquitetura **aprovada, ainda não construída**. O que existe hoje está em [`CLAUDE.md`](../../CLAUDE.md) e em [`docs/architecture/pipeline.md`](../architecture/pipeline.md). Os motivos de cada escolha estão no [design](../superpowers/specs/2026-12-26-scientific-latex-copilot-design.md#3-abordagens-consideradas).

## Visão geral

```mermaid
flowchart LR
    Navegador -->|HTTPS na implantação| Front[frontend<br/>Next.js]
    Front -->|lista de rotas permitidas| API[backend<br/>FastAPI e LangGraph]
    API --> PG[(PostgreSQL<br/>e pgvector)]
    API --> MinIO[(MinIO)]
    API -->|inicia a indexação| Airflow
    Airflow --> MinIO
    Airflow --> PG
    Airflow --> OpenAI
    API --> OpenAI
    API --> Crossref
    API -.->|Entrega 2| TeX[Compilador LaTeX<br/>isolado]
    API -.->|Entrega 4| Consensus
```

- O navegador fala apenas com o front, que repassa `/api/*`. A sessão usa um único endereço.
- O compilador não tem rede externa, segredos nem acesso ao Docker.
- As portas são publicadas somente em `127.0.0.1`. Expor o serviço é tarefa de implantação.

## Pastas

```
frontend/src/   app, assets, components/{common,ui,layout}, hooks, context, services, store, utils
backend/src/    config, routes, controllers, middleware, validations,
                services/{prompts,adapters}, models, utils, app.py, server.py
backend/tests/
airflow/  infra/  scripts/  docs/
```

Pastas só são criadas quando têm conteúdo. Arquivos enviados ficam no MinIO, nunca no disco da API.

## Camadas do backend

```mermaid
flowchart TD
    Routes[routes, middleware] --> Controllers[controllers, validations]
    Controllers --> Services[services]
    Services --> Models[models: entidades e interfaces]
    Adapters[services/adapters] --> Models
    App[app.py] -->|cria e entrega| Adapters
    App --> Services
    App --> Routes
```

| Camada | Pode importar | Não pode conter |
|---|---|---|
| `models/` | nenhuma outra | entrada e saída |
| `services/` | `models/`, `utils/` | FastAPI, SQL, adapters |
| `services/adapters/` | `models/`, `config/`, `utils/` | regra de negócio |
| `controllers/` | `services/`, `models/`, `validations/` | regra de negócio, SQL |
| `app.py` | todas | regra de negócio |

Um teste percorre os imports e protege essas regras.

## Estado no frontend
- **TanStack Query:** dados do servidor.
- **Zustand:** estado de tela, como painel aberto e seleção.
- **React Hook Form e Zod:** formulários e validação imediata. A validação do servidor prevalece.

## Dados da Entrega 1

Os nomes de tabelas e colunas são **proposta**, exceto `knowledge_files` e as tabelas existentes. As migrações definem a forma final.

```mermaid
erDiagram
    accounts ||--o{ sessions : abre
    accounts ||--o{ knowledge_files : possui
    accounts ||--o{ bib_references : possui
    knowledge_files }o--o| documents : indexa
    knowledge_files }o--o| bib_references : origina
    documents ||--|{ document_chunks : divide
    bib_references ||--o{ reference_events : registra

    accounts {
        text id PK "tambem e o tenant_id"
        text email UK
        text password_hash
        bool must_change_password
        text appearance "suave, relevo, puro ou vintage"
        text color_mode "sistema, claro ou escuro"
    }
    sessions {
        text token_hash PK
        timestamptz expires_at
    }
    knowledge_files {
        text tenant_id
        text path
        text content_hash
        bigint size_bytes
        text status
        text failure_reason
    }
    bib_references {
        text tenant_id
        text citation_key
        text doi
        text status
        jsonb fields
        jsonb field_sources
    }
    reference_events {
        text tenant_id
        text kind
        timestamptz created_at
    }
```

- Tabelas com `tenant_id` têm RLS `ENABLE` e `FORCE`. Toda consulta define `app.current_tenant` antes, na mesma transação.
- `accounts` e `sessions` são lidas antes de o tenant existir. Não têm RLS por tenant e ficam restritas ao repositório de identidade.
- Quem administra o banco ou o Airflow consegue ler trechos. A interface informa isso.

## Fluxo de sincronização

```mermaid
sequenceDiagram
    actor Pessoa
    participant Front
    participant API
    participant MinIO
    participant Airflow
    participant Banco

    Pessoa->>Front: escolhe a pasta
    Front->>Front: calcula o hash de cada arquivo
    Front->>API: POST /v1/knowledge/sync
    API->>Banco: compara e guarda o plano
    API-->>Front: novos, alterados, movidos e removidos
    Pessoa->>Front: confirma
    loop cada arquivo novo ou alterado
        Front->>API: PUT /v1/knowledge/files
        API->>API: confere caminho, conteúdo e hash
        API->>MinIO: grava em tenant_id/conhecimento/
    end
    Front->>API: POST /v1/knowledge/sync/{id}/apply
    API->>Airflow: pede a indexação da pessoa
    Airflow->>MinIO: lê
    Airflow->>Banco: grava trechos e estados
    loop enquanto houver arquivo em andamento
        Front->>API: GET /v1/knowledge/files
        API-->>Front: estados
    end
```

## Estados do arquivo

```mermaid
stateDiagram-v2
    [*] --> Enviando
    Enviando --> NaFila: envio conferido
    Enviando --> Falhou: arquivo recusado
    NaFila --> Indexando
    Indexando --> Disponivel: indexado
    Indexando --> Falhou: erro ou 15 min sem progresso
    Falhou --> NaFila: tentar de novo
    Disponivel --> Enviando: arquivo alterado
    Disponivel --> [*]: removido
```

## Contrato HTTP da Entrega 1

Sob `/v1`, com sessão. O tenant vem da conta, e `X-Tenant-ID` é ignorado nestas rotas.

| Rota | Função |
|---|---|
| `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/password` | conta |
| `PATCH /auth/me` | guarda a aparência e o modo da própria conta |
| `POST /knowledge/sync` | compara e devolve o plano, sem alterar arquivos |
| `PUT /knowledge/files` | envia um arquivo |
| `POST /knowledge/sync/{id}/apply` | aplica o plano confirmado e pede a indexação |
| `GET /knowledge/files` | lista com paginação e filtro |
| `POST /knowledge/files/{id}/retry` | tenta de novo |
| `GET`, `POST`, `PATCH`, `DELETE /references` | lista e edição |
| `POST /references/{id}/confirm`, `POST /references/merge` | conferência |
| `GET /references.bib` | download |

As rotas atuais com `X-Tenant-ID` continuam para operação e testes, sem repasse pelo front.

## Segurança
- Senha com Argon2id. Sessão opaca, guardada como hash, em cookie `HttpOnly`, `Secure` e `SameSite=Lax`.
- `Origin` conferido em toda requisição que altera dados.
- Cada serviço recebe somente as próprias variáveis. A API usa credencial do MinIO limitada ao bucket.
- Texto de fontes é tratado como dado, nunca como instrução.
- Mudanças do coautor exigem aprovação da pessoa.

## Qualidade
- Testes unitários com clientes falsos, sem chaves nem rede.
- Vitest e Playwright no front, E2E com a stack completa.
- Makefile como ponto único: GitHub Actions e Jenkins chamam os mesmos alvos.
