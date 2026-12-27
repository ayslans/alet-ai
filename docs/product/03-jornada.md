# 03. Jornada

## Como o problema é resolvido hoje

Hipótese, a confirmar nas conversas previstas em [02. Usuários](02-usuarios.md#como-validar).

| Passo atual | Ferramenta usual | O que o copiloto oferece |
|---|---|---|
| Guardar PDFs | pasta do computador | a mesma pasta, sincronizada |
| Montar o `.bib` | gerenciador ou edição manual | referências identificadas e conferidas |
| Reencontrar um trecho | busca em cada PDF | busca no acervo, com página |
| Procurar literatura | buscador acadêmico | Consensus, com origem identificada |
| Escrever e compilar | editor LaTeX | editor por seção com PDF ao lado |
| Revisar | leitura própria e de colegas | verificações e pareceres simulados |

## Modelo conceitual

As ligações usam apenas verbos. Os nomes das caixas são os nomes usados na interface.

```mermaid
flowchart LR
    Pessoa -->|sincroniza| Pasta
    Pasta -->|contém| Arquivo
    Arquivo -->|origina| Referencia[Referência]
    Arquivo -->|divide-se em| Trecho
    Consensus -->|sugere| Referencia
    Referencia -->|registra| Procedencia[Procedência]
    Pessoa -->|confirma| Referencia
    Pessoa -->|escreve| Manuscrito
    Manuscrito -->|divide-se em| Secao[Seção]
    Secao -->|apresenta| Citacao[Citação]
    Citacao -->|aponta para| Referencia
    Citacao -->|apoia-se em| Trecho
    Coautor -->|consulta| Trecho
    Coautor -->|cria| Proposta
    Proposta -->|modifica| Secao
    Pessoa -->|decide sobre| Proposta
    Percurso -->|organiza| Manuscrito
    Percurso -->|reúne| Etapa
    Pessoa -->|aprova| Etapa
    Verificacao[Verificação] -->|examina| Citacao
    Parecer -->|avalia| Manuscrito
    Parecer -->|gera| Plano[Plano de revisão]
    Plano -->|orienta| Proposta
    Manuscrito -->|resulta em| Exportacao[Exportação]
```

### O que o modelo define na interface
- **Navegação:** Início, Manuscrito e Conhecimento. Cada item aparece quando sua entrega estiver disponível.
- **Abas de Conhecimento:** Arquivos e Referências.
- **Filtros:** arquivos por pasta e estado; referências por estado e origem.
- **Vocabulário:** "Referência" é o registro bibliográfico; "Arquivo" é o documento; "Citação" é o uso da referência no texto. Os termos não são intercambiáveis.

## Blueprint 1: do acervo às referências (Entrega 1)

| | Entrar | Escolher a pasta | Conferir mudanças | Acompanhar | Conferir referências | Baixar |
|---|---|---|---|---|---|---|
| **Ação da pessoa** | informa e-mail e senha | seleciona a pasta | lê o resumo e confirma remoções | observa os estados | corrige, aceita ou recusa sugestões | pede o arquivo |
| **Ponto de contato** | tela de entrada | Início e Conhecimento | resumo da sincronização | lista de arquivos | aba Referências | botão Baixar |
| **O que o sistema mostra** | erro claro ou acesso | leitura da pasta em andamento | novos, alterados, movidos e removidos | Enviando, Na fila, Indexando, Disponível, Falhou | Confirmada, Conferir, Incompleta, Retratada | quantas entradas ficaram de fora |
| | *linha de visibilidade* | | | | | |
| **Bastidores** | confere a senha e abre a sessão | calcula o hash no navegador | compara com o acervo e guarda o plano | envia ao MinIO, extrai, divide e indexa | consulta DOI e título, une duplicatas | gera o arquivo a partir do banco |
| **Apoio** | PostgreSQL | acesso a arquivos do navegador | PostgreSQL | MinIO, Airflow, OpenAI, pgvector | Crossref | PostgreSQL |
| **Risco percebido** | conta bloqueada por tentativas | navegador sem acesso contínuo | pasta errada | demora sem explicação | dado bibliográfico incorreto | entrada incompleta |
| **Resposta** | tempo de espera informado | nova seleção, com instrução | confirmação com a quantidade digitada | estado por arquivo e prazo de 15 minutos | nunca confirmar sem dupla checagem | contagem e atalho para as pendentes |

## Blueprint 2: escrever com o coautor (Entregas 2 a 4)

| | Criar o manuscrito | Pedir ajuda | Avaliar a proposta | Ler o PDF | Ampliar a literatura |
|---|---|---|---|---|---|
| **Ação da pessoa** | escolhe o modelo | descreve a mudança em uma seção | lê a diferença e as evidências, aprova ou recusa | acompanha a prévia | busca e importa artigos |
| **Ponto de contato** | página de manuscritos | campo do coautor | cartão de proposta | visor de PDF | painel de fontes |
| **O que o sistema mostra** | seções prontas para editar | etapas do agente | texto anterior, texto novo e trechos citados | última versão válida | origem Consensus identificada |
| | *linha de visibilidade* | | | | |
| **Bastidores** | cria o repositório do manuscrito | busca no acervo, redige e confere as citações | grava a versão aprovada | compila de forma isolada | respeita a fila e guarda a resposta em cache |
| **Apoio** | Git | LangGraph, OpenAI, pgvector | Git, PostgreSQL | TeX Live | Consensus |
| **Risco percebido** | modelo incompatível com a revista | resposta sem fonte | mudança indesejada | erro de compilação | cota encerrada |
| **Resposta** | modelos identificados por norma | trecho e página obrigatórios | desfazer a qualquer momento | mensagem filtrada, com a seção | o app segue com a pasta |

## Blueprint 3: percurso completo (Entregas 5 a 7)

```mermaid
flowchart LR
    P1[1. Pesquisa] --> D1{Aprova?}
    D1 -->|sim| P2[2. Escrita]
    D1 -->|ajustar| P1
    P2 --> P25[2.5 Integridade]
    P25 --> D2{Pendências resolvidas?}
    D2 -->|não| P2
    D2 -->|sim| P3[3. Revisão por pares]
    P3 --> D3{O que acatar?}
    D3 --> P4[4. Revisão]
    P4 --> P45[4.5 Integridade final]
    P45 --> D4{Aprova a versão?}
    D4 -->|ajustar| P4
    D4 -->|sim| P5[5. Finalização]
```

| | Pesquisa | Escrita | Integridade | Revisão por pares | Finalização |
|---|---|---|---|---|---|
| **Ação da pessoa** | responde perguntas e aprova o plano | aprova a estrutura e cada seção | corrige ou libera com justificativa | decide sobre cada ponto | revisa declarações e exporta |
| **O que o sistema mostra** | pergunta, método e referências iniciais | estrutura e propostas | relatório por tipo de verificação | cinco pareceres e uma síntese | versão final, declaração de IA e CRediT |
| | *linha de visibilidade* | | | | |
| **Bastidores** | compara artigos por motivo, método e achados | redige por seção | separa checagem por código e julgamento do modelo | gera cada parecer sem ver os demais | confere tudo de novo e monta o pacote |
| **Momento de decisão** | sempre uma ação na tela | sempre uma ação na tela | sempre uma ação na tela | sempre uma ação na tela | sempre uma ação na tela |

O percurso é opcional, e a pessoa pode entrar em qualquer etapa. Voltar a uma etapa invalida apenas as verificações afetadas.

## Oportunidades observadas
- A primeira sincronização é o momento de maior espera. Mostrar referências assim que cada arquivo fica pronto, sem aguardar o conjunto.
- A conferência de referências concentra o esforço da pessoa. Ordenar primeiro as que pedem decisão.
- A evidência ao lado da citação é o principal argumento de confiança. Ela deve estar visível antes da aprovação, sem exigir clique.
