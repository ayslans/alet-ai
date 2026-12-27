# Protótipo navegável do Alet

Publicado em **https://alet-ai.netlify.app**. Serve para avaliar o percurso e a linguagem visual antes do desenvolvimento.

| Arquivo | Conteúdo |
|---|---|
| [`index.html`](index.html) | página inicial, em português e inglês |
| [`app.html`](app.html) | entrada, Início, Conhecimento, Manuscrito e Perfil |
| [`_headers`](_headers) | cabeçalhos de segurança do Netlify |

## O que é simulado

- **Entrada:** o usuário de teste aparece na própria tela, e a conferência ocorre só no navegador. Ela não protege nada.
- **Dados:** arquivos, autores, fontes e trechos são fictícios. Nenhum arquivo da pessoa é lido ou enviado, e tudo fica guardado no navegador.
- **Sugestões, auditoria, Consensus e revisores:** respostas prontas, sem IA e sem consulta externa.
- **PDF:** é uma prévia na tela, sem compilar LaTeX. O erro de compilação e o limite do Consensus são acionados em Comandos.
- **Exportação:** o `.zip` é real, com `main.tex` e `references.bib` de conteúdo fictício.

O protótipo mostra recursos de várias entregas ao mesmo tempo. O que o produto oferece em cada uma está em [05. Histórias](../product/05-historias.md).

## Abrir e publicar

Abra `index.html` no navegador; não há instalação. Para publicar uma mudança, envie os três arquivos da tabela em **Deploys**, no projeto `alet-ai` do Netlify. O envio é manual: um push no GitHub não atualiza o site.
