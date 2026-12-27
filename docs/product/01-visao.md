# 01. Visão

**Alet** é um copiloto científico em LaTeX.

## Alinhamento inicial

### Qual problema o produto resolve
Escrever um artigo científico exige alternar entre pasta de PDFs, gerenciador de referências, editor LaTeX, buscador de literatura e assistente de IA. Cada passagem entre ferramentas abre espaço para referência incompleta, citação que a fonte não sustenta e perda do contexto.

### De que forma
Um app web reúne essas etapas. A pessoa sincroniza sua pasta de referências, escreve em LaTeX com apoio de agentes e lê o PDF ao lado. Cada citação mostra o trecho da fonte que a sustenta, e nenhuma mudança do agente entra no texto sem aprovação.

### Quem são os usuários
Pessoas que pesquisam e escrevem artigos em LaTeX, em um grupo de até 50 contas, e quem administra essas contas. Os perfis estão em [02. Usuários](02-usuarios.md).

### Objetivos do produto
Propostas, a confirmar com quem patrocina o projeto:

| Objetivo | Como saberemos |
|---|---|
| Acelerar a passagem da pasta de PDFs às referências conferidas | tempo entre a primeira sincronização e o primeiro `references.bib` baixado |
| Dar confiança a cada citação | proporção de citações com trecho e página conferidos na exportação |
| Manter a autoria com a pessoa | toda mudança do agente tem uma aprovação registrada |
| Controlar o custo de IA | uso de tokens por conta e por etapa |

Não há metas numéricas ainda. Elas dependem da primeira medição com uso real.

## Product Vision Board

**Visão:** permitir que cada pessoa pesquisadora escreva com mais fluidez e publique com a segurança de saber de onde vem cada afirmação.

| Público | Necessidades | Produto | Objetivos |
|---|---|---|---|
| Docentes e pesquisadores | Referências organizadas e completas | App web próprio, acessado pelo navegador | Encurtar o caminho entre leitura e escrita |
| Estudantes de pós-graduação | Citações com evidência visível | Conhecimento privado por pessoa | Elevar a confiança nas citações |
| Quem administra as contas | Padrão ABNT sem ajuste manual | Coautor que propõe e espera aprovação | Manter a pessoa no comando do texto |
| | Apoio para planejar, revisar e finalizar | Percurso opcional, da pesquisa à exportação | Tornar o custo de IA previsível |

**O que diferencia:** a origem de cada informação fica à vista, a pessoa decide cada avanço e a verificação separa o que o código conferiu, o que o modelo julgou e o que não foi verificado.

**Viabilidade:** a busca híbrida, os trechos com página, o agente e a ingestão já existem neste repositório. O front, as contas, a sincronização da pasta e a compilação LaTeX são novos.

## Entregas

| Entrega | Resultado para a pessoa |
|---|---|
| 1. Conhecimento | sincroniza a pasta e baixa um `references.bib` conferido |
| 2. Manuscrito | escreve por seção e lê o PDF ao lado |
| 3. Coautor | recebe propostas com diferença e evidências |
| 4. Consensus | amplia a literatura sem sair do app |
| 5. Percurso | avança por etapas que ela mesma aprova |
| 6. Revisão por pares simulada | antecipa críticas e organiza as respostas |
| 7. Finalização | refina o texto, declara o uso de IA e exporta |

## Fora do escopo

Edição simultânea por várias pessoas, pastas de equipe, cadastro aberto, cobrança, edição do `.tex` no celular, OCR, modelos de IA locais e qualquer recurso para contornar detectores de texto de IA. A revisão sistemática com PRISMA será tratada depois da Entrega 7, com design próprio.
