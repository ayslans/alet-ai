# Documentação de produto do Alet

Documentação de UX, requisitos e arquitetura do Alet, o copiloto científico em LaTeX.

| Documento | Responde a |
|---|---|
| [01. Visão](01-visao.md) | Que problema resolvemos, para quem e com que objetivo |
| [02. Usuários](02-usuarios.md) | Quem usa, do que precisa e o que ainda é hipótese |
| [03. Jornada](03-jornada.md) | Quais são os conceitos e como a experiência acontece, por dentro e por fora |
| [04. Requisitos](04-requisitos.md) | O que o sistema deve fazer |
| [05. Histórias](05-historias.md) | Como cada perfil usa cada funcionalidade e quando ela está pronta |
| [06. Design system](06-design-system.md) | Como a interface se apresenta e se comporta |
| [07. Arquitetura](07-arquitetura.md) | Como o sistema é organizado |
| [08. Evidências](08-evidencias.md) | Que estudos sustentam a interface e o que foi medido |
| [Tokens e componentes](../design-system/README.md) | O que usar para construir a interface |
| [Protótipo](../prototype/README.md) | Como o percurso funciona, com dados fictícios |

O protótipo está publicado em **https://alet-ai.netlify.app**.

## Códigos

- `F01`: funcionalidade. `RF01`: requisito funcional. `RNF01`: requisito não funcional.
- `HU01`: história de usuário. `TEC01`: tarefa técnica, sem história própria.
- Cada código tem um único lugar de definição. Os demais documentos apenas o citam. Código retirado não é reutilizado.

A cadeia é: funcionalidade, requisito, história, issue. A matriz está no fim de [04. Requisitos](04-requisitos.md#matriz-de-rastreabilidade).

## Relação com o design

O [design aprovado](../superpowers/specs/2026-12-26-scientific-latex-copilot-design.md) registra as decisões e seus motivos. Estes documentos as detalham para o trabalho do dia a dia. A Entrega 1 está detalhada; as Entregas 2 a 7 recebem um design curto antes de começar, e suas histórias podem mudar.

Itens marcados como **hipótese** ainda não foram validados com usuários. Itens marcados como **proposta** são escolhas da equipe que podem ser corrigidas.
