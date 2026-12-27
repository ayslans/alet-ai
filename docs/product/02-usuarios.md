# 02. Usuários

> Todo o conteúdo deste documento é **hipótese**. Os perfis e as proto-personas partem do escopo do produto, não de entrevistas. Servem para orientar decisões até a validação descrita no fim da página.

## Perfis

| Perfil | Objetivo principal | Necessidades |
|---|---|---|
| **Pesquisador** | Publicar artigos com referências corretas | Encontrar trechos no próprio acervo, citar com evidência e cumprir a norma da revista |
| **Estudante de pós-graduação** | Concluir dissertação, tese ou primeiro artigo | Orientação por etapas, padrão ABNT pronto e retorno antes da entrega |
| **Administrador** | Manter o serviço disponível para o grupo | Criar e encerrar contas, controlar custo e proteger os dados |

### Pesquisador
- **Contexto de atuação:** universidade ou instituto; vários projetos em paralelo; acervo grande e construído ao longo dos anos.
- **Objetivos e tarefas:** escrever, responder a pareceres e adaptar o texto ao modelo da revista.
- **Dores e expectativas:** conferir referência a referência consome tempo. Espera controle total sobre o texto.
- **Conhecimento técnico e frequência:** usa LaTeX com segurança. Uso intenso perto de prazos.

### Estudante de pós-graduação
- **Contexto de atuação:** programa de mestrado ou doutorado, com orientação periódica.
- **Objetivos e tarefas:** delimitar o problema, revisar a literatura, escrever e ajustar o texto à norma.
- **Dores e expectativas:** insegurança sobre método e citação. Espera saber qual é o próximo passo.
- **Conhecimento técnico e frequência:** LaTeX básico, apoiado em modelos prontos. Uso semanal ou diário.

### Administrador
- **Contexto de atuação:** responsável técnico pelo servidor do grupo.
- **Objetivos e tarefas:** criar contas, redefinir senhas, definir limites e excluir dados quando solicitado.
- **Dores e expectativas:** quer operações curtas, previsíveis e documentadas.
- **Conhecimento técnico e frequência:** confortável com linha de comando. Uso esporádico.

Orientadores acompanham o trabalho fora do app, pelo PDF exportado, porque o compartilhamento de manuscritos está fora do escopo.

## Proto-personas

Nomes fictícios.

### Darci, 46 anos, perfil Pesquisador

| Pergunta | Resposta |
|---|---|
| **Q1.** Profissão | Docente em universidade pública |
| **Q2.** Escolaridade | Doutorado |
| **Q3.** Como se descreve | Exigente com fontes e com pouco tempo |
| **Q4.** Preocupações | Publicar uma citação que a fonte não sustenta |
| **C1.** Rotina com aplicações | Editor LaTeX no computador, gerenciador de referências, e-mail |
| **E1.** Do que gosta | Ver o PDF atualizado enquanto escreve |
| **E2.** Do que não gosta | Assistente que altera o texto sem avisar |
| **E3.** Dispositivos | Computador para escrever, celular para ler |
| **E4.** Como aprende | Explorando a ferramenta |
| **E5.** Passo a passo ou atalhos | Atalhos |
| **E6.** Como memoriza melhor | Lendo |
| **E7.** Interação social | Prefere discrição |
| **P1.** Problemas a resolver | Campos incompletos no `.bib` e trechos difíceis de reencontrar |
| **P2.** O que ajudaria | Referência conferida e trecho com página ao lado da citação |
| **S1.** Soluções atuais | Zotero, Overleaf e assistentes de IA de uso geral |
| **S2.** O que há de essencial nelas | Organização do acervo e compilação sem instalar nada |
| **S3.** O que é dispensável | Alternar entre ferramentas para concluir uma citação |

### Alexis, 28 anos, perfil Estudante de pós-graduação

| Pergunta | Resposta |
|---|---|
| **Q1.** Profissão | Bolsista de mestrado |
| **Q2.** Escolaridade | Graduação completa, mestrado em andamento |
| **Q3.** Como se descreve | Dedicação alta e dúvidas sobre o método |
| **Q4.** Preocupações | Prazo de qualificação e críticas da banca |
| **C1.** Rotina com aplicações | Leitura de PDFs, notas, videochamadas e editor de texto |
| **E1.** Do que gosta | Modelos prontos e exemplos |
| **E2.** Do que não gosta | Mensagens de erro do LaTeX sem explicação |
| **E3.** Dispositivos | Notebook e celular |
| **E4.** Como aprende | Pesquisando e perguntando a colegas |
| **E5.** Passo a passo ou atalhos | Passo a passo |
| **E6.** Como memoriza melhor | Vendo representações gráficas |
| **E7.** Interação social | Compartilha com colegas próximos |
| **P1.** Problemas a resolver | Saber por onde começar e quando o texto está pronto |
| **P2.** O que ajudaria | Etapas claras, perguntas que orientem e revisão simulada |
| **S1.** Soluções atuais | Buscadores acadêmicos, Mendeley e assistentes de IA de uso geral |
| **S2.** O que há de essencial nelas | Rapidez para localizar literatura |
| **S3.** O que é dispensável | Respostas sem fonte verificável |

### Ariel, 35 anos, perfil Administrador

| Pergunta | Resposta |
|---|---|
| **Q1.** Profissão | Analista de sistemas de um grupo de pesquisa |
| **Q2.** Escolaridade | Graduação completa |
| **Q3.** Como se descreve | Pragmatismo e atenção à segurança |
| **Q4.** Preocupações | Vazamento de dados e custo inesperado de API |
| **C1.** Rotina com aplicações | Terminal, painéis de monitoramento e repositórios Git |
| **E1.** Do que gosta | Comandos curtos com resultado claro |
| **E2.** Do que não gosta | Configuração que só existe na interface |
| **E3.** Dispositivos | Computador |
| **E4.** Como aprende | Lendo a documentação |
| **E5.** Passo a passo ou atalhos | Atalhos |
| **E6.** Como memoriza melhor | Lendo |
| **E7.** Interação social | Prefere discrição |
| **P1.** Problemas a resolver | Contas, exclusão de dados e limites de uso |
| **P2.** O que ajudaria | Comandos no Makefile e uso registrado por conta |
| **S1.** Soluções atuais | Scripts próprios e serviços contratados por pessoa |
| **S2.** O que há de essencial nelas | Controle sobre os dados |
| **S3.** O que é dispensável | Painéis com informação que ninguém usa |

## Como validar

Conversar com três a cinco pessoas de cada um dos dois primeiros perfis antes da Entrega 2, com o roteiro acima e uma sessão de uso da Entrega 1. Três perguntas têm mais efeito sobre o produto:

1. Como a pessoa organiza hoje a pasta de referências, e em que navegador e sistema trabalha?
2. O que a faria confiar, ou deixar de confiar, em uma citação proposta por um agente?
3. Ela prefere entrar em um percurso por etapas ou pedir ajuda pontual?

Cada resposta que contrariar uma hipótese altera este documento e as histórias afetadas.
