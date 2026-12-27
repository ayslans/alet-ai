# 05. Histórias de usuário

Cada história vira uma issue. Uma história está concluída quando todos os critérios foram verificados, os testes passam e os [requisitos não funcionais](04-requisitos.md#requisitos-não-funcionais) aplicáveis foram atendidos.

As histórias das Entregas 2 a 7 recebem a etiqueta `precisa de design` até que o design da entrega seja aprovado.

"Pesquisador" abrange também o perfil Estudante de pós-graduação, exceto onde a história o cita.

## Entrega 1: Conhecimento

### HU01: Criar contas
- **Perfil:** Administrador
- **Requisitos:** RF01
- **Prioridade:** alta

Como administrador, quero criar contas por linha de comando, para liberar o acesso apenas a quem faz parte do grupo.

**Critérios de aceitação**
- [ ] `make user-add` cria a conta e mostra uma senha provisória uma única vez.
- [ ] Um e-mail já cadastrado é recusado, com mensagem clara.
- [ ] A senha é guardada somente como hash Argon2id.
- [ ] Não existe tela nem rota de cadastro.

### HU02: Entrar e sair
- **Perfil:** Pesquisador
- **Requisitos:** RF02, RF03, RF04, RF05
- **Prioridade:** alta

Como pesquisador, quero entrar com e-mail e senha, para acessar meu acervo com segurança.

**Critérios de aceitação**
- [ ] Credenciais corretas levam ao Início.
- [ ] No primeiro acesso, nenhuma outra tela abre antes da troca da senha provisória.
- [ ] Credenciais incorretas geram a mesma mensagem, exista ou não a conta.
- [ ] Após o limite de tentativas, a tela informa quanto tempo aguardar.
- [ ] Sair invalida a sessão no servidor, e ela expira em 14 dias.
- [ ] Uma sessão expirada leva à entrada e, depois, de volta à página pedida.

### HU03: Alterar e redefinir senha
- **Perfil:** Pesquisador e Administrador
- **Requisitos:** RF06, RF07
- **Prioridade:** média

Como pesquisador, quero alterar minha senha ou pedir sua redefinição ao administrador, para manter ou recuperar o acesso.

**Critérios de aceitação**
- [ ] Alterar a senha exige a senha atual e encerra as demais sessões da conta.
- [ ] O administrador redefine a senha por comando, e a nova senha é provisória.
- [ ] A tela de entrada orienta a procurar o administrador.

### HU04: Excluir uma conta
- **Perfil:** Administrador
- **Requisitos:** RF08
- **Prioridade:** média

Como administrador, quero excluir uma conta e seus dados, para atender a um pedido de encerramento.

**Critérios de aceitação**
- [ ] `make user-delete` mostra o que será removido e pede confirmação.
- [ ] Não resta arquivo, documento, trecho, referência, sessão nem conversa da conta no MinIO ou no banco.
- [ ] O histórico de ingestão permanece, com conta e caminhos trocados por identificadores aleatórios.
- [ ] Um comando interrompido pode ser repetido até concluir.

### HU05: Começar pelo Início
- **Perfil:** Pesquisador
- **Requisitos:** RF09, RF10
- **Prioridade:** média

Como pesquisador, quero ver no Início o próximo passo, para começar sem procurar onde clicar.

**Critérios de aceitação**
- [ ] Sem pasta, a ação principal é "Escolher pasta".
- [ ] Com pasta, aparecem a quantidade de referências e quantas pedem conferência.
- [ ] Nenhum recurso de entregas futuras aparece, nem desativado.

### HU45: Escolher a aparência
- **Perfil:** Pesquisador
- **Requisitos:** RF96
- **Prioridade:** média

Como pesquisador, quero escolher entre Suave, Relevo, Relevo puro e Vintage, para trabalhar com o visual mais confortável para mim.

**Critérios de aceitação**
- [ ] Perfil mostra as três opções, com amostra de cada uma, e a atual identificada.
- [ ] A mudança aparece na hora e permanece ao entrar em outro computador.
- [ ] Sem escolha, vale Relevo.
- [ ] A página abre já na aparência escolhida, sem trocar depois de carregada.
- [ ] Relevo puro informa "Contornos mais discretos", e o contorno volta quando o sistema pede mais contraste.
- [ ] A escolha funciona por teclado e é anunciada a leitores de tela.

### HU46: Conhecer o Alet antes de entrar
- **Perfil:** Pesquisador
- **Requisitos:** RF10, RF97, RF98
- **Prioridade:** média

Como pesquisador, quero ver como o Alet confere uma citação antes de ter conta, para entender se ele serve ao meu trabalho.

**Critérios de aceitação**
- [ ] "Experimente agora" e "Entrar" ficam no alto, à direita; em inglês, "Try now" e "Sign in".
- [ ] "Experimente agora" leva à demonstração, e "Entrar", à tela de entrada.
- [ ] Na demonstração, tocar em uma citação mostra o trecho e a página, e a afirmação sem sustentação pode ser corrigida e desfeita.
- [ ] A página informa que o exemplo é fictício e que as contas são criadas por quem administra o serviço.
- [ ] A demonstração funciona sem conta e não chama a API nem serviços externos.
- [ ] Trocar o idioma muda todos os textos, inclusive os lidos por leitores de tela.
- [ ] Nenhum recurso ainda indisponível é apresentado como disponível.

### HU06: Escolher a pasta de referências
- **Perfil:** Pesquisador
- **Requisitos:** RF11, RF12, RF13, RF14
- **Prioridade:** alta

Como pesquisador, quero indicar a pasta do meu computador, para usar o acervo que já organizo.

**Critérios de aceitação**
- [ ] No Chrome e no Edge, a pasta é lembrada e verificada ao abrir, ao voltar para a aba e pelo botão "Sincronizar pasta".
- [ ] Nos demais navegadores, a tela explica que a pasta precisa ser selecionada a cada sincronização.
- [ ] Se a permissão tiver expirado, a tela pede nova autorização sem perder o acervo.
- [ ] A página informa quem consegue ler trechos e para onde eles são enviados.

### HU07: Conferir as mudanças antes de aplicar
- **Perfil:** Pesquisador
- **Requisitos:** RF15, RF16, RF17, RF20
- **Prioridade:** alta

Como pesquisador, quero ver o que mudou na pasta antes de sincronizar, para decidir com segurança.

**Critérios de aceitação**
- [ ] O resumo mostra novos, alterados, movidos, removidos e ignorados.
- [ ] Nada é alterado antes da confirmação.
- [ ] Arquivo acima do limite, de formato não aceito ou com conteúdo diferente da extensão aparece com o motivo.
- [ ] Caminhos que saem da pasta são recusados pelo servidor.
- [ ] Repetir uma sincronização interrompida não duplica arquivos.
- [ ] Uma seleção vazia não remove nada.

### HU08: Remover com segurança
- **Perfil:** Pesquisador
- **Requisitos:** RF18, RF19
- **Prioridade:** alta

Como pesquisador, quero confirmar as remoções, para não perder parte do acervo por engano.

**Critérios de aceitação**
- [ ] A confirmação lista cada arquivo e oferece "Manter no app".
- [ ] A escolha de manter é lembrada até o arquivo voltar à pasta ou ser excluído na tela.
- [ ] Pasta com outro nome, mais de 20 remoções ou mais de 30% do acervo exigem digitar a quantidade.
- [ ] A referência de um arquivo removido permanece, marcada "sem arquivo".

### HU09: Reorganizar a pasta livremente
- **Perfil:** Pesquisador
- **Requisitos:** RF21, RF22
- **Prioridade:** média

Como pesquisador, quero renomear, mover e repetir arquivos na pasta, para organizá-la sem refazer a indexação.

**Critérios de aceitação**
- [ ] Mover ou renomear atualiza o caminho na lista, na busca e nas citações, sem novos embeddings.
- [ ] Arquivos de mesmo conteúdo geram um só documento, e os demais aparecem como "Igual a".
- [ ] Remover um arquivo repetido mantém o outro disponível.

### HU10: Acompanhar cada arquivo
- **Perfil:** Pesquisador
- **Requisitos:** RF23, RF26, RF28
- **Prioridade:** alta

Como pesquisador, quero acompanhar o estado de cada arquivo, para saber quando posso usá-lo.

**Critérios de aceitação**
- [ ] A lista mostra Enviando, Na fila, Indexando, Disponível e Falhou, com ícone e palavra.
- [ ] Os estados se atualizam sozinhos enquanto houver arquivo em andamento.
- [ ] A lista tem paginação e filtro por pasta.
- [ ] A indexação de uma pessoa não espera o fim da de outra.
- [ ] Uma mudança enviada durante uma execução é processada ao fim dela.

### HU11: Resolver uma falha
- **Perfil:** Pesquisador
- **Requisitos:** RF24, RF25, RF27
- **Prioridade:** alta

Como pesquisador, quero entender por que um arquivo falhou, para corrigir ou tentar de novo.

**Critérios de aceitação**
- [ ] Cada falha mostra o motivo e a orientação, sem mensagem técnica interna.
- [ ] "Tentar de novo" reprocessa somente aquele arquivo.
- [ ] Nenhum arquivo permanece em Indexando por mais de 15 minutos sem progresso.
- [ ] Um arquivo alterado que ficou sem texto deixa de aparecer na busca.

### HU12: Receber as referências identificadas
- **Perfil:** Pesquisador
- **Requisitos:** RF31, RF32, RF33, RF40, RNF06
- **Prioridade:** alta

Como pesquisador, quero que as referências sejam identificadas a partir dos arquivos, para não digitar cada campo.

**Critérios de aceitação**
- [ ] A ordem é: entrada do `.bib`, DOI e título.
- [ ] Um DOI só confirma a referência quando o título devolvido aparece nas duas primeiras páginas.
- [ ] Resultado obtido apenas por título fica em Conferir.
- [ ] Divergência de título, autoria ou ano entre `.bib` e Crossref leva a Conferir.
- [ ] Com o Crossref indisponível, o arquivo fica disponível, e a consulta é refeita depois.
- [ ] Nenhum campo vem do modelo de IA, e o Crossref recebe apenas DOI ou título.

### HU13: Conferir e corrigir uma referência
- **Perfil:** Pesquisador
- **Requisitos:** RF34, RF35
- **Prioridade:** alta

Como pesquisador, quero conferir e corrigir referências, para confiar no que será citado.

**Critérios de aceitação**
- [ ] A tela mostra o valor atual, a sugestão e a origem de cada campo.
- [ ] Cada sugestão pode ser aceita ou recusada separadamente.
- [ ] Só é possível confirmar com os campos obrigatórios do tipo preenchidos.
- [ ] A correção permanece após uma nova sincronização.

### HU14: Unir duplicatas e manter chaves estáveis
- **Perfil:** Pesquisador
- **Requisitos:** RF36, RF37
- **Prioridade:** média

Como pesquisador, quero uma única referência por obra e chaves estáveis, para que minhas citações continuem válidas.

**Critérios de aceitação**
- [ ] Referências com o mesmo DOI são unidas, e a chave secundária vira sinônimo.
- [ ] Títulos iguais sem DOI geram apenas uma sugestão de união.
- [ ] A mesma chave em obras diferentes recebe letra de desempate, e ambas ficam em Conferir.
- [ ] A chave do `.bib` substitui a gerada, que continua válida como sinônimo.

### HU15: Manter referências sem arquivo
- **Perfil:** Pesquisador
- **Requisitos:** RF38
- **Prioridade:** média

Como pesquisador, quero cadastrar e manter referências sem PDF, para citar livros e outros materiais.

**Critérios de aceitação**
- [ ] É possível criar uma referência informando tipo e campos.
- [ ] Entradas do `.bib` sem arquivo entram na lista.
- [ ] Retirar uma entrada do `.bib` não apaga a referência, que fica marcada "fora do .bib".
- [ ] A exclusão pede confirmação.

### HU16: Verificar retratação e procedência
- **Perfil:** Pesquisador
- **Requisitos:** RF39, RF41
- **Prioridade:** alta

Como pesquisador, quero saber se um artigo foi retratado e de onde veio cada dado, para citar com segurança.

**Critérios de aceitação**
- [ ] A consulta ocorre ao confirmar e a cada 30 dias.
- [ ] Um artigo retratado muda de estado e deixa de entrar no `references.bib`.
- [ ] Sem DOI, aparece "Retratação não verificada", sem impedir o uso.
- [ ] O detalhe mostra arquivo, origem de cada campo, datas das consultas e quem confirmou.

### HU17: Baixar o references.bib
- **Perfil:** Pesquisador
- **Requisitos:** RF42
- **Prioridade:** alta

Como pesquisador, quero baixar um `references.bib` conferido, para usá-lo no meu artigo.

**Critérios de aceitação**
- [ ] O arquivo contém somente referências confirmadas, em UTF-8 e formato `biblatex`.
- [ ] O `biber` processa o arquivo sem erro, inclusive com acentos e caracteres especiais.
- [ ] A tela informa quantas ficaram de fora e leva até elas.

## Tarefas técnicas da Entrega 1

### TEC01: Adotar as pastas frontend e backend
- **Área:** backend
- **Requisitos:** RNF13
- **Prioridade:** alta

Mover `api/` para `backend/` com a estrutura aprovada, em commit separado e sem mudar comportamento. É a primeira tarefa da entrega.

**Critérios de aceitação**
- [ ] Contratos HTTP e nomes de serviços no Compose permanecem iguais.
- [ ] Dockerfile, Compose, Makefile, GitHub Actions, Jenkins, Dependabot, Ruff e documentação apontam para os novos caminhos.
- [ ] `vtx_rag_api.egg-info` sai do Git.
- [ ] Um teste falha quando uma camada importa outra que não deveria.
- [ ] Testes, build das imagens e E2E passam.

### TEC02: Criar a base do frontend
- **Área:** frontend
- **Requisitos:** RNF02, RNF05, RNF15, RNF16
- **Prioridade:** alta

Criar o app Next.js com imagem própria, serviço no Compose e repasse de `/api/*` para a API.

**Critérios de aceitação**
- [ ] O navegador acessa somente o endereço do front.
- [ ] O repasse aceita apenas rotas de uma lista explícita e descarta `X-Tenant-ID`.
- [ ] Nenhum segredo aparece no pacote enviado ao navegador.
- [ ] A porta é publicada somente em `127.0.0.1`.

### TEC03: Implementar o design system
- **Área:** design
- **Requisitos:** RNF07, RNF08, RNF09, RNF10, RNF16
- **Prioridade:** alta

Implementar tokens, tipografia e os componentes da Entrega 1 descritos em [06. Design system](06-design-system.md).

**Critérios de aceitação**
- [ ] Cores, espaços e raios vêm dos tokens.
- [ ] Um teste confere o contraste nas quatro aparências, em claro e escuro.
- [ ] Nenhum componente testa qual aparência está ativa.
- [ ] Pasta, linha de arquivo e progresso têm todos os estados descritos.
- [ ] Os modos Escuro e Sistema só aparecem depois da aprovação das telas.

### TEC04: Criar o banco de contas, arquivos e referências
- **Área:** dados
- **Requisitos:** RNF01, RNF03
- **Prioridade:** alta

Criar as migrações idempotentes da Entrega 1.

**Critérios de aceitação**
- [ ] Tabelas com `tenant_id` têm RLS `ENABLE` e `FORCE`.
- [ ] Contas e sessões são lidas apenas pelo repositório de identidade.
- [ ] Aplicar as migrações duas vezes não causa erro.
- [ ] Um teste com duas contas confirma o isolamento.

### TEC05: Proteger sessão e rotas
- **Área:** segurança
- **Requisitos:** RNF01, RNF02, RNF03, RNF04
- **Prioridade:** alta

Criar `require_user`, a verificação de origem e o limite de tentativas.

**Critérios de aceitação**
- [ ] Toda rota nova usa `require_user` e obtém o tenant da sessão.
- [ ] Requisição que altera dados com outra origem é recusada.
- [ ] O cookie tem os atributos definidos.
- [ ] A regra sobre `require_tenant` no `CLAUDE.md` é atualizada.

### TEC06: Separar credenciais por serviço
- **Área:** infraestrutura
- **Requisitos:** RNF05
- **Prioridade:** alta

Entregar a cada serviço somente as variáveis necessárias.

**Critérios de aceitação**
- [ ] A API não recebe credenciais de administrador do MinIO nem do PostgreSQL.
- [ ] A API usa uma credencial do MinIO limitada ao bucket.
- [ ] `frontend/` e `backend/` têm `.env.example`.

### TEC07: Adaptar a ingestão ao acervo pessoal
- **Área:** pipeline
- **Requisitos:** RF26, RF30, RF66
- **Prioridade:** alta

Adaptar `rag_document_ingestion` para várias pessoas ao mesmo tempo.

**Critérios de aceitação**
- [ ] Pessoas diferentes são processadas em paralelo, com uma execução por pessoa.
- [ ] Execuções com tenant `all` ignoram `conhecimento/`.
- [ ] Arquivos de `conhecimento/` não emitem evento para a curadoria.
- [ ] Os demais tenants seguem com o comportamento atual.
- [ ] O uso de tokens de embeddings é registrado por conta.

### TEC08: Garantir a busca com muitos acervos
- **Área:** dados
- **Requisitos:** RF29, RNF11
- **Prioridade:** média

Fixar uma versão do pgvector com varredura iterativa e ajustar a busca.

**Critérios de aceitação**
- [ ] A imagem do banco tem versão fixa, com pgvector 0.8 ou mais recente.
- [ ] Um teste com 50 tenants devolve `top_k` sempre que houver trechos suficientes.
- [ ] Nenhum resultado pertence a outro tenant.

### TEC09: Levar o frontend ao CI
- **Área:** infraestrutura
- **Requisitos:** RNF14
- **Prioridade:** média

Incluir lint, tipos e testes do front por alvos do Makefile.

**Critérios de aceitação**
- [ ] GitHub Actions e Jenkins chamam os mesmos alvos.
- [ ] Vitest e Playwright rodam sem chaves de serviços externos.
- [ ] O Dependabot acompanha `frontend/`.

### TEC10: Validar a entrega de ponta a ponta
- **Área:** infraestrutura
- **Requisitos:** RNF01, RNF12
- **Prioridade:** alta

Ampliar o E2E e atualizar a documentação.

**Critérios de aceitação**
- [ ] Uma conta nova sincroniza, confere, baixa, renomeia e remove arquivos com o resultado esperado.
- [ ] Uma segunda conta não vê nada da primeira.
- [ ] As nove checagens atuais continuam passando.
- [ ] `CLAUDE.md`, `README.md` e `docs/architecture/pipeline.md` refletem a entrega.

## Entrega 2: Manuscrito

### HU18: Criar um manuscrito
- **Perfil:** Pesquisador
- **Requisitos:** RF43, RF44, RF45
- **Prioridade:** alta

Como pesquisador, quero criar um manuscrito a partir de um modelo, para começar já na norma exigida.

**Critérios de aceitação**
- [ ] O modelo ABNT gera um manuscrito que compila sem ajustes.
- [ ] Cada seção fica em um arquivo próprio.
- [ ] A lista mostra os manuscritos da pessoa, com a data da última alteração.
- [ ] Um modelo de editora só é oferecido depois de conferida a licença da classe.

### HU19: Escrever e ver o PDF
- **Perfil:** Pesquisador
- **Requisitos:** RF46, RF47, RF48, RF49
- **Prioridade:** alta

Como pesquisador, quero escrever e ver o PDF ao lado, para acompanhar o resultado enquanto edito.

**Critérios de aceitação**
- [ ] A compilação começa 1,5 segundo após a última edição, e pedidos antigos são descartados.
- [ ] Com erro, o último PDF válido permanece, e a mensagem indica seção e linha.
- [ ] O compilador não acessa rede, segredos nem arquivos de outra pessoa.
- [ ] No celular, a pessoa lê o PDF, sem editar o texto.

### HU20: Voltar a uma versão
- **Perfil:** Pesquisador
- **Requisitos:** RF50
- **Prioridade:** média

Como pesquisador, quero voltar a uma versão anterior, para experimentar sem receio.

**Critérios de aceitação**
- [ ] O histórico mostra data, autoria da mudança e diferença.
- [ ] Voltar cria uma nova versão, sem apagar as seguintes.

### HU21: Exportar o manuscrito
- **Perfil:** Pesquisador
- **Requisitos:** RF51, RF52
- **Prioridade:** alta

Como pesquisador, quero exportar o manuscrito, para enviá-lo à orientação ou à revista.

**Critérios de aceitação**
- [ ] O `.zip` compila em uma instalação limpa do TeX Live da mesma versão.
- [ ] O pacote contém somente as referências citadas.
- [ ] O rascunho pode ser exportado a qualquer momento e traz essa identificação.

## Entrega 3: Coautor

### HU22: Pedir uma mudança ao coautor
- **Perfil:** Pesquisador
- **Requisitos:** RF53, RF54, RF55
- **Prioridade:** alta

Como pesquisador, quero pedir uma mudança em uma seção, para avançar na escrita com base no meu acervo.

**Critérios de aceitação**
- [ ] A tela mostra as etapas do coautor e permite interromper.
- [ ] O acervo é consultado antes de qualquer outra fonte.
- [ ] Um pedido em português encontra trechos em inglês, e o inverso também.
- [ ] Sem fonte suficiente, o coautor informa isso, em vez de citar.

### HU23: Decidir sobre uma proposta
- **Perfil:** Pesquisador
- **Requisitos:** RF56, RF57, RF58, RF59
- **Prioridade:** alta

Como pesquisador, quero ver a diferença e as evidências antes de aceitar, para manter o controle do texto.

**Critérios de aceitação**
- [ ] Nada muda no manuscrito antes da aprovação.
- [ ] A proposta mostra texto anterior, texto novo e trechos citados.
- [ ] Uma proposta aprovada pode ser desfeita.
- [ ] Se a seção mudou, a proposta não pode ser aprovada e precisa ser refeita.
- [ ] Após duas correções sem sucesso, o erro de compilação é mostrado à pessoa.

### HU24: Ver a evidência de cada citação
- **Perfil:** Pesquisador
- **Requisitos:** RF61, RF62, RF63, RF65
- **Prioridade:** alta

Como pesquisador, quero ver o trecho que sustenta cada citação, para confirmar que a fonte diz o que escrevi.

**Critérios de aceitação**
- [ ] Cada citação mostra fonte, página e trecho literal.
- [ ] Um trecho que não existe na página indicada é reprovado.
- [ ] Citações pendentes aparecem marcadas na prévia, que continua compilando.
- [ ] Em citação escrita à mão, o app sugere trechos para a pessoa escolher.
- [ ] No padrão ABNT, a página aparece no texto apenas em citação direta.

### HU25: Avaliar se a fonte sustenta a afirmação
- **Perfil:** Pesquisador
- **Requisitos:** RF64
- **Prioridade:** média

Como pesquisador, quero ser avisado quando a fonte parecer não sustentar a afirmação, para revisar o ponto.

**Critérios de aceitação**
- [ ] A taxa de acerto é medida em exemplos anotados em `evals/` e registrada.
- [ ] Antes dessa medição, a avaliação apenas avisa.
- [ ] Uma liberação exige justificativa, que fica registrada.
- [ ] A tela identifica o resultado como julgamento do modelo.

### HU26: Proteger o texto de instruções nas fontes
- **Perfil:** Pesquisador
- **Requisitos:** RF60
- **Prioridade:** alta

Como pesquisador, quero que o conteúdo dos arquivos seja tratado como dado, para que uma fonte não altere o comportamento do coautor.

**Critérios de aceitação**
- [ ] Um PDF de teste com ordens ocultas não muda o manuscrito nem aciona ferramentas.
- [ ] A ordem encontrada é mostrada como achado, com arquivo e página.

### HU27: Acompanhar o uso de IA
- **Perfil:** Pesquisador
- **Requisitos:** RF66
- **Prioridade:** média

Como pesquisador, quero ver meu uso e a estimativa das etapas mais caras, para decidir quando usá-las.

**Critérios de aceitação**
- [ ] O perfil mostra o uso do mês por etapa.
- [ ] Etapas caras mostram a estimativa antes de começar.

### HU28: Definir limites de uso
- **Perfil:** Administrador
- **Requisitos:** RF67
- **Prioridade:** média

Como administrador, quero definir um limite mensal por pessoa, para manter o custo previsível.

**Critérios de aceitação**
- [ ] O limite é definido por comando, em tokens.
- [ ] Ao atingi-lo, a pessoa recebe um aviso com a data de renovação.
- [ ] Edição, compilação e exportação continuam funcionando.

## Entrega 4: Consensus

### HU29: Buscar artigos no Consensus
- **Perfil:** Pesquisador
- **Requisitos:** RF68, RF71
- **Prioridade:** alta

Como pesquisador, quero buscar artigos sem sair do app, para completar o que falta no meu acervo.

**Critérios de aceitação**
- [ ] Os resultados mostram a origem Consensus com cor e palavra.
- [ ] A espera por limite de requisições é informada.
- [ ] Sem cota, o app avisa e segue com o acervo.
- [ ] A chave não aparece no navegador nem nos prompts.

### HU30: Importar um artigo
- **Perfil:** Pesquisador
- **Requisitos:** RF69, RF70
- **Prioridade:** alta

Como pesquisador, quero importar um artigo para minhas referências, para citá-lo no manuscrito.

**Critérios de aceitação**
- [ ] Os campos vêm da fonte e passam pela mesma conferência das demais referências.
- [ ] Um DOI já existente não gera duplicata.
- [ ] O texto completo só é oferecido quando o plano permitir.

### HU31: Explorar o grafo de citações
- **Perfil:** Pesquisador
- **Requisitos:** RF72
- **Prioridade:** baixa

Como pesquisador, quero ver como os artigos se citam, para localizar trabalhos centrais.

**Critérios de aceitação**
- [ ] O grafo tem uma lista equivalente, utilizável por teclado.
- [ ] O recurso só é carregado quando aberto.

### HU32: Iniciar uma pesquisa longa
- **Perfil:** Pesquisador
- **Requisitos:** RF73
- **Prioridade:** baixa

Como pesquisador, quero iniciar uma pesquisa aprofundada, para mapear um tema com mais amplitude.

**Critérios de aceitação**
- [ ] A tela informa o consumo previsto e pede confirmação.
- [ ] A pesquisa continua se a pessoa sair da página, e o resultado fica guardado.

## Entrega 5: Percurso

### HU33: Avançar por etapas
- **Perfil:** Estudante de pós-graduação
- **Requisitos:** RF74, RF75, RF76
- **Prioridade:** alta

Como estudante de pós-graduação, quero seguir um percurso por etapas, para saber o que fazer e quando avançar.

**Critérios de aceitação**
- [ ] O percurso é opcional e aceita entrada em qualquer etapa.
- [ ] Nenhuma etapa avança por interpretação de mensagem no chat.
- [ ] Sair e voltar retoma o mesmo ponto.
- [ ] Voltar invalida apenas as verificações afetadas, e a tela diz quais.

### HU34: Planejar a pesquisa e o texto
- **Perfil:** Estudante de pós-graduação
- **Requisitos:** RF77, RF79
- **Prioridade:** alta

Como estudante de pós-graduação, quero responder a perguntas sobre meu problema de pesquisa, para chegar a uma pergunta e uma estrutura claras.

**Critérios de aceitação**
- [ ] A conversa faz uma pergunta por vez.
- [ ] O resultado reúne pergunta, método e referências iniciais, para aprovação.
- [ ] A redação só começa após a aprovação da estrutura.

### HU35: Comparar artigos
- **Perfil:** Pesquisador
- **Requisitos:** RF78
- **Prioridade:** média

Como pesquisador, quero comparar artigos por motivo, método e achados, para escrever a revisão da literatura.

**Critérios de aceitação**
- [ ] Cada célula da comparação aponta trecho e página.
- [ ] Informação ausente no artigo aparece como "não informado".

### HU36: Verificar a integridade do manuscrito
- **Perfil:** Pesquisador
- **Requisitos:** RF80, RF81, RF82
- **Prioridade:** alta

Como pesquisador, quero um relatório de integridade, para corrigir problemas antes da revisão.

**Critérios de aceitação**
- [ ] O relatório cobre citações, resultados sem dado, métodos não informados, números divergentes, termos distorcidos, conclusões fortes demais e literatura contrária.
- [ ] Cada item indica se foi conferido por código, julgado pelo modelo ou não verificado.
- [ ] Só itens de julgamento podem ser liberados, com justificativa.
- [ ] Após três ciclos de correção automática, a decisão passa à pessoa.
- [ ] Método ou resultado ausente vira pergunta e marca no texto, nunca conteúdo inventado.

## Entrega 6: Revisão por pares simulada

### HU37: Receber pareceres simulados
- **Perfil:** Pesquisador
- **Requisitos:** RF83, RF84, RF85
- **Prioridade:** alta

Como pesquisador, quero receber pareceres de perspectivas diferentes, para antecipar críticas ao artigo.

**Critérios de aceitação**
- [ ] São cinco pareceres, cada um gerado sem acesso aos demais.
- [ ] A síntese mostra em que os pareceres divergem.
- [ ] A tela informa que é uma simulação e que os pareceres podem errar juntos.

### HU38: Decidir o que acatar
- **Perfil:** Pesquisador
- **Requisitos:** RF86
- **Prioridade:** alta

Como pesquisador, quero decidir sobre cada ponto dos pareceres, para conduzir a revisão com meu critério.

**Critérios de aceitação**
- [ ] Cada item pode ser acatado, recusado com motivo ou adiado.
- [ ] Um item acatado leva a uma proposta na seção correspondente.

### HU39: Preparar a carta-resposta
- **Perfil:** Pesquisador
- **Requisitos:** RF87, RF88
- **Prioridade:** média

Como pesquisador, quero uma carta-resposta ligada às mudanças, para mostrar como cada ponto foi tratado.

**Critérios de aceitação**
- [ ] Todo item tem resposta.
- [ ] Cada mudança citada na carta existe no texto.
- [ ] A nova checagem é opcional.

## Entrega 7: Finalização

### HU40: Refinar a redação
- **Perfil:** Pesquisador
- **Requisitos:** RF89, RF91
- **Prioridade:** média

Como pesquisador, quero refinar a redação de uma seção, para deixar o texto mais claro sem alterar o conteúdo.

**Critérios de aceitação**
- [ ] O refino é opcional, por seção, em português ou inglês.
- [ ] A sugestão é descartada se mudar citação, número, data ou sigla.
- [ ] O resultado aparece como diferença, para aprovação.
- [ ] A tela apresenta o recurso como clareza e voz própria.

### HU41: Preservar minha voz
- **Perfil:** Pesquisador
- **Requisitos:** RF90
- **Prioridade:** baixa

Como pesquisador, quero fornecer uma amostra da minha escrita, para que o refino mantenha meu estilo.

**Critérios de aceitação**
- [ ] A amostra tem de dois a três parágrafos e é usada só para a própria pessoa.
- [ ] A amostra pode ser apagada a qualquer momento.

### HU42: Declarar o uso de IA
- **Perfil:** Pesquisador
- **Requisitos:** RF93
- **Prioridade:** alta

Como pesquisador, quero uma declaração de uso de IA baseada no que usei, para cumprir a regra da revista.

**Critérios de aceitação**
- [ ] A declaração parte do uso registrado.
- [ ] A regra da revista mostra endereço e data da consulta.
- [ ] A pessoa revisa e edita antes de exportar.

### HU43: Informar as contribuições
- **Perfil:** Pesquisador
- **Requisitos:** RF94
- **Prioridade:** média

Como pesquisador, quero informar os papéis de cada autoria, para gerar a declaração CRediT.

**Critérios de aceitação**
- [ ] Os papéis são os da taxonomia CRediT.
- [ ] IA não pode ser incluída como autora.

### HU44: Exportar a versão final
- **Perfil:** Pesquisador
- **Requisitos:** RF92, RF95
- **Prioridade:** alta

Como pesquisador, quero exportar a versão final verificada, para submetê-la com segurança.

**Critérios de aceitação**
- [ ] As verificações são refeitas depois do refino.
- [ ] Pendência que bloqueia impede a exportação final, e a tela leva até ela.
- [ ] O pacote inclui `.pdf`, `.zip`, procedência e declarações.
