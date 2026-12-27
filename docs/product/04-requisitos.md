# 04. Requisitos

Os requisitos da Entrega 1 estão fechados. Os das Entregas 2 a 7 expressam a direção aprovada e serão revistos no design de cada entrega.

## Catálogo de funcionalidades

| Código | Funcionalidade | Entrega |
|---|---|---|
| F01 | Conta e acesso | 1 |
| F02 | Início e transparência | 1 |
| F03 | Sincronização da pasta | 1 |
| F04 | Indexação e acompanhamento | 1 |
| F05 | Referências | 1 |
| F06 | Manuscritos e modelos | 2 |
| F07 | Edição e PDF | 2 |
| F08 | Histórico e exportação | 2 |
| F09 | Coautor | 3 |
| F10 | Confiança nas citações | 3 |
| F11 | Uso e limites | 3 |
| F12 | Busca no Consensus | 4 |
| F13 | Grafo e pesquisas longas | 4 |
| F14 | Percurso | 5 |
| F15 | Planejamento guiado | 5 |
| F16 | Integridade do manuscrito | 5 |
| F17 | Pareceres simulados | 6 |
| F18 | Plano de revisão e resposta | 6 |
| F19 | Refino editorial | 7 |
| F20 | Declarações e versão final | 7 |

## Requisitos funcionais

### F01. Conta e acesso

| Código | Requisito |
|---|---|
| RF01 | O sistema deve permitir que o administrador crie contas por linha de comando, com senha provisória. |
| RF02 | O sistema deve exigir a troca da senha provisória no primeiro acesso. |
| RF03 | O sistema deve permitir a entrada com e-mail e senha. |
| RF04 | O sistema deve limitar tentativas de entrada por conta e por endereço e exibir erro que não revele se a conta existe. |
| RF05 | O sistema deve permitir encerrar a sessão e expirá-la após 14 dias. |
| RF06 | O sistema deve permitir que a pessoa altere a própria senha. |
| RF07 | O sistema deve permitir que o administrador redefina a senha de uma conta. |
| RF08 | O sistema deve permitir que o administrador exclua uma conta com todos os seus dados, mantendo apenas o histórico de ingestão anonimizado. |

### F02. Início e transparência

| Código | Requisito |
|---|---|
| RF09 | O sistema deve mostrar no Início a ação "Escolher pasta" quando não houver pasta e a quantidade de referências quando houver. |
| RF10 | O sistema deve apresentar somente recursos já disponíveis. |
| RF11 | O sistema deve informar, em Conhecimento, que quem administra o serviço consegue ler trechos e que os trechos são processados pela OpenAI. |
| RF96 | O sistema deve permitir que cada pessoa escolha a aparência, entre Suave, Relevo, Relevo puro e Vintage, e o modo, entre Sistema, Claro e Escuro, e manter a escolha na conta. |
| RF97 | O sistema deve apresentar, antes da entrada, uma página inicial com demonstração interativa de dados fictícios, sem exigir conta. |
| RF98 | O sistema deve oferecer a página inicial em português do Brasil e em inglês. |

### F03. Sincronização da pasta

| Código | Requisito |
|---|---|
| RF12 | O sistema deve permitir escolher uma pasta do computador por conta. |
| RF13 | O sistema deve lembrar a pasta no Chrome e no Edge e verificar mudanças ao abrir, ao voltar para a aba e por botão. |
| RF14 | O sistema deve permitir selecionar a pasta novamente nos demais navegadores. |
| RF15 | O sistema deve comparar a pasta com o acervo e apresentar arquivos novos, alterados, movidos, removidos e ignorados antes de aplicar qualquer mudança. |
| RF16 | O sistema deve aceitar `.pdf`, `.txt`, `.md` e `.bib`, com até 50 MB por arquivo, 1.000 arquivos e 2 GB por pessoa. |
| RF17 | O sistema deve conferir no servidor o caminho, o conteúdo e o hash de cada arquivo. |
| RF18 | O sistema deve pedir confirmação de remoções, listar os arquivos e oferecer "Manter no app". |
| RF19 | O sistema deve exigir a quantidade digitada quando a pasta tiver outro nome ou a remoção passar de 20 arquivos ou 30% do acervo. |
| RF20 | O sistema deve permitir repetir uma sincronização interrompida sem duplicar arquivos e nunca tratar seleção vazia como remoção total. |
| RF21 | O sistema deve atualizar arquivos movidos ou renomeados sem gerar embeddings de novo. |
| RF22 | O sistema deve indexar uma única vez arquivos de conteúdo igual e identificar os demais como "Igual a". |

### F04. Indexação e acompanhamento

| Código | Requisito |
|---|---|
| RF23 | O sistema deve exibir o estado de cada arquivo: Enviando, Na fila, Indexando, Disponível ou Falhou. |
| RF24 | O sistema deve informar o motivo da falha, a orientação correspondente e a opção de tentar de novo. |
| RF25 | O sistema deve marcar como Falhou o arquivo que passar 15 minutos sem progresso. |
| RF26 | O sistema deve processar pessoas diferentes ao mesmo tempo, com uma execução por pessoa, e atender ao fim dela os pedidos recebidos durante a execução. |
| RF27 | O sistema deve retirar da busca a versão anterior de arquivo removido, sem texto ou igual a outro. |
| RF28 | O sistema deve listar arquivos com paginação e filtro por pasta. |
| RF29 | O sistema deve buscar somente no acervo da própria pessoa e devolver a quantidade pedida sempre que houver trechos suficientes. |
| RF30 | O sistema deve manter os arquivos de Conhecimento fora da curadoria e das execuções destinadas a todos os tenants. |

### F05. Referências

| Código | Requisito |
|---|---|
| RF31 | O sistema deve identificar a referência de cada PDF pelo `.bib`, depois pelo DOI e, por último, pelo título. |
| RF32 | O sistema deve classificar cada referência como Confirmada, Conferir, Incompleta ou Retratada. |
| RF33 | O sistema deve confirmar automaticamente somente a entrada completa do `.bib` da pessoa, sem divergência com o Crossref, ou o DOI cujo título também apareça no início do PDF. |
| RF34 | O sistema deve permitir corrigir campos, aceitar ou recusar sugestões e confirmar uma referência. |
| RF35 | O sistema deve preservar as correções da pessoa nas sincronizações seguintes. |
| RF36 | O sistema deve unir referências com o mesmo DOI e apenas sugerir a união de títulos iguais sem DOI. |
| RF37 | O sistema deve manter chaves únicas, com sinônimos para chaves anteriores e letra de desempate para obras diferentes. |
| RF38 | O sistema deve permitir criar e excluir referências e manter, identificadas, as que ficarem "sem arquivo" ou "fora do .bib". |
| RF39 | O sistema deve consultar retratação no Crossref ao confirmar e a cada 30 dias, e exibir "Retratação não verificada" quando não houver DOI. |
| RF40 | O sistema deve concluir a indexação mesmo sem acesso ao Crossref e repetir a consulta depois. |
| RF41 | O sistema deve exibir a procedência de cada referência: arquivo, origem dos campos, consultas e confirmação. |
| RF42 | O sistema deve gerar o `references.bib` somente com entradas confirmadas e informar quantas ficaram de fora. |

### F06. Manuscritos e modelos

| Código | Requisito |
|---|---|
| RF43 | O sistema deve permitir criar, listar e abrir manuscritos. |
| RF44 | O sistema deve oferecer o modelo ABNT e, depois dele, IEEE, Elsevier e Springer, conforme a licença de cada classe. |
| RF45 | O sistema deve organizar o manuscrito em um arquivo `.tex` por seção. |

### F07. Edição e PDF

| Código | Requisito |
|---|---|
| RF46 | O sistema deve permitir editar cada seção e salvar as alterações. |
| RF47 | O sistema deve compilar após 1,5 segundo sem edição e descartar pedidos antigos. |
| RF48 | O sistema deve mostrar o PDF ao lado do texto e, em caso de erro, manter a última versão válida com mensagem filtrada. |
| RF49 | O sistema deve compilar em ambiente isolado, sem rede e com limites de tempo, memória e processos. |

### F08. Histórico e exportação

| Código | Requisito |
|---|---|
| RF50 | O sistema deve registrar cada alteração salva ou aprovada e permitir voltar a qualquer versão. |
| RF51 | O sistema deve exportar `.pdf` e `.zip` com fontes, figuras, classes e apenas as referências citadas. |
| RF52 | O sistema deve permitir exportar um rascunho a qualquer momento, identificado como rascunho. |

### F09. Coautor

| Código | Requisito |
|---|---|
| RF53 | O sistema deve permitir pedir ao coautor uma mudança em uma seção. |
| RF54 | O sistema deve mostrar as etapas do coautor enquanto ele trabalha. |
| RF55 | O sistema deve buscar primeiro no acervo da pessoa, em português e em inglês. |
| RF56 | O sistema deve apresentar cada mudança como proposta, com diferença e evidências, e alterar o texto somente após aprovação. |
| RF57 | O sistema deve permitir aprovar, recusar e desfazer uma proposta. |
| RF58 | O sistema deve exigir nova proposta quando a seção tiver mudado depois da anterior. |
| RF59 | O sistema deve devolver ao coautor, no máximo duas vezes, o erro de compilação causado por uma proposta. |
| RF60 | O sistema deve tratar texto de fontes como dado e mostrar à pessoa, como achado, qualquer ordem encontrada nele. |

### F10. Confiança nas citações

| Código | Requisito |
|---|---|
| RF61 | O sistema deve guardar, para cada citação, a referência, a página e o trecho literal que a sustenta. |
| RF62 | O sistema deve conferir por código a chave, o trecho, a página e a retratação. |
| RF63 | O sistema deve marcar pendências na prévia e impedir a passagem de etapa e a exportação final enquanto existirem. |
| RF64 | O sistema deve avaliar se a fonte sustenta a afirmação, apenas avisando até que a avaliação tenha sido medida, e depois permitir liberação com justificativa. |
| RF65 | O sistema deve ajudar a localizar o trecho das citações escritas à mão. |

### F11. Uso e limites

| Código | Requisito |
|---|---|
| RF66 | O sistema deve registrar o uso de tokens por conta e etapa e mostrar estimativa antes das etapas mais caras. O registro começa na Entrega 1. |
| RF67 | O sistema deve permitir que o administrador defina um limite mensal por pessoa, mantendo edição, compilação e exportação quando ele for atingido. |

### F12. Busca no Consensus

| Código | Requisito |
|---|---|
| RF68 | O sistema deve permitir buscar artigos no Consensus e identificar essa origem em todas as telas. |
| RF69 | O sistema deve importar um artigo para as referências com os dados informados pela fonte. |
| RF70 | O sistema deve permitir consultar o texto completo quando o plano contratado permitir. |
| RF71 | O sistema deve respeitar o limite de requisições, informar esperas e continuar com o acervo quando a cota acabar. |

### F13. Grafo e pesquisas longas

| Código | Requisito |
|---|---|
| RF72 | O sistema deve exibir o grafo de citações com uma lista equivalente. |
| RF73 | O sistema deve pedir confirmação antes de iniciar pesquisas longas e extrações em lote. |

### F14. Percurso

| Código | Requisito |
|---|---|
| RF74 | O sistema deve oferecer o percurso como opção e permitir entrada em qualquer etapa. |
| RF75 | O sistema deve avançar somente por ação da pessoa na tela e retomar o percurso do mesmo ponto. |
| RF76 | O sistema deve permitir voltar a uma etapa e invalidar apenas as verificações afetadas. |

### F15. Planejamento guiado

| Código | Requisito |
|---|---|
| RF77 | O sistema deve conduzir perguntas para refinar o problema, o método e as referências iniciais. |
| RF78 | O sistema deve comparar artigos por motivo, método e achados e apoiar a revisão narrativa. |
| RF79 | O sistema deve submeter a estrutura do texto à aprovação antes da redação. |

### F16. Integridade do manuscrito

| Código | Requisito |
|---|---|
| RF80 | O sistema deve produzir um relatório de integridade que separe o que o código conferiu, o que o modelo julgou e o que não foi verificado. |
| RF81 | O sistema deve limitar a correção automática a três ciclos e permitir liberar, com justificativa, somente o que for julgamento. |
| RF82 | O sistema deve perguntar por métodos e resultados ausentes e marcar a lacuna no texto. |

### F17. Pareceres simulados

| Código | Requisito |
|---|---|
| RF83 | O sistema deve gerar cinco pareceres separados: adequação à revista, domínio, método, perspectiva externa e contraponto. |
| RF84 | O sistema deve reunir os pareceres em uma síntese que preserve as divergências. |
| RF85 | O sistema deve informar que se trata de simulação e que ela não prevê a decisão da revista. |

### F18. Plano de revisão e resposta

| Código | Requisito |
|---|---|
| RF86 | O sistema deve transformar os pareceres em itens que a pessoa acata, recusa com motivo ou adia. |
| RF87 | O sistema deve montar a carta-resposta e conferir se cada item foi respondido e se a mudança existe no texto. |
| RF88 | O sistema deve oferecer uma nova checagem opcional após a revisão. |

### F19. Refino editorial

| Código | Requisito |
|---|---|
| RF89 | O sistema deve oferecer refino opcional por seção, em português e inglês, entregue como diferença. |
| RF90 | O sistema deve permitir fornecer e apagar uma amostra de escrita, usada apenas para a própria pessoa. |
| RF91 | O sistema deve descartar o refino que altere citações, números, datas ou siglas. |

### F20. Declarações e versão final

| Código | Requisito |
|---|---|
| RF92 | O sistema deve repetir as verificações depois do refino e antes da exportação final. |
| RF93 | O sistema deve montar a declaração de uso de IA a partir do uso registrado, para revisão da pessoa. |
| RF94 | O sistema deve registrar os papéis CRediT informados pela pessoa e nunca listar IA como autora. |
| RF95 | O sistema deve exportar a versão final com procedência e declarações. |

## Requisitos não funcionais

Valem para todas as entregas.

| Código | Requisito | Verificação |
|---|---|---|
| RNF01 | Uma pessoa nunca acessa dados de outra. | testes de isolamento com duas contas e RLS `FORCE` nas tabelas com `tenant_id` |
| RNF02 | O `tenant_id` vem sempre da sessão. | teste que envia `X-Tenant-ID` pelo front e confirma que é ignorado |
| RNF03 | Senhas usam Argon2id, e a sessão fica em cookie `HttpOnly`, `Secure` e `SameSite=Lax`. | teste do cabeçalho e da tabela de contas |
| RNF04 | Requisições que alteram dados exigem `Origin` autorizado. | teste com origem diferente |
| RNF05 | Segredos ficam no servidor, e cada serviço recebe apenas as variáveis de que precisa. | inspeção do Compose e do pacote do front |
| RNF06 | O modelo nunca preenche campo bibliográfico. | teste do serviço de referências |
| RNF07 | Texto cumpre contraste de 4,5:1 em todas as aparências, e contornos de campos, 3:1. Relevo puro é exceção no contorno: exige escolha da pessoa e recupera o contorno quando o sistema pede mais contraste. | teste automático dos tokens |
| RNF08 | Toda ação funciona por teclado, com foco visível, e nenhum estado depende só de cor. | Playwright e revisão manual |
| RNF09 | Animações respeitam a preferência de movimento reduzido. | Playwright com a preferência ativa |
| RNF10 | A interface funciona de 360 a 1.440 px ou mais, sem rolagem horizontal da página. | Playwright nas larguras de referência |
| RNF11 | O serviço atende até 50 contas. | teste de busca com 50 tenants |
| RNF12 | Falha de Crossref ou Consensus não interrompe o trabalho local. | teste com cliente falso indisponível |
| RNF13 | Regras de negócio não dependem de framework nem de banco. | teste de imports entre camadas |
| RNF14 | Testes unitários não chamam serviços externos. | CI sem chaves |
| RNF15 | Portas são publicadas somente em `127.0.0.1`. | inspeção do Compose |
| RNF16 | Fontes e ícones são servidos pelo próprio app. | teste de requisições externas da página |

## Matriz de rastreabilidade

As issues são ligadas às histórias pelo código no título.

| Funcionalidade | Requisitos | Histórias e tarefas |
|---|---|---|
| F01 | RF01 a RF08 | HU01, HU02, HU03, HU04 |
| F02 | RF09 a RF11, RF96 a RF98 | HU05, HU06, HU45, HU46 |
| F03 | RF12 a RF22 | HU06, HU07, HU08, HU09 |
| F04 | RF23 a RF30 | HU10, HU11, TEC07, TEC08 |
| F05 | RF31 a RF42 | HU12, HU13, HU14, HU15, HU16, HU17 |
| F06 | RF43 a RF45 | HU18 |
| F07 | RF46 a RF49 | HU19 |
| F08 | RF50 a RF52 | HU20, HU21 |
| F09 | RF53 a RF60 | HU22, HU23, HU26 |
| F10 | RF61 a RF65 | HU24, HU25 |
| F11 | RF66 a RF67 | HU27, HU28, TEC07 |
| F12 | RF68 a RF71 | HU29, HU30 |
| F13 | RF72 a RF73 | HU31, HU32 |
| F14 | RF74 a RF76 | HU33 |
| F15 | RF77 a RF79 | HU34, HU35 |
| F16 | RF80 a RF82 | HU36 |
| F17 | RF83 a RF85 | HU37 |
| F18 | RF86 a RF88 | HU38, HU39 |
| F19 | RF89 a RF91 | HU40, HU41 |
| F20 | RF92 a RF95 | HU42, HU43, HU44 |

## Questões em aberto

- **Consensus:** os termos de uso precisam confirmar se cache e uso de uma chave por várias pessoas são permitidos. Decide RF68 a RF73, antes da Entrega 4.
- **Figuras:** a exportação inclui figuras, mas o envio delas ao manuscrito ainda não foi definido. Decidir no design da Entrega 2.
- **Página inicial:** a versão aprovada mostra escrita e Consensus, que chegam depois da Entrega 1, e RF10 só permite apresentar o que já está disponível. Decidir se ela estreia adaptada na Entrega 1 ou completa quando esses recursos existirem.
- **Modo escuro:** os valores existem nas quatro aparências, mas Escuro e Sistema só aparecem no seletor após a aprovação das telas escuras.
