# 08. Evidências de interface

Registra os estudos e normas que orientam a interface, como cada um se aplica e o que já foi medido. As medições são do [protótipo](../prototype/README.md), que simula IA, compilador e Consensus. Não houve teste com usuários: nada aqui comprova que o Alet reduz erros ou esforço.

## Fontes e aplicação

| Fonte | O que sustenta | Aplicação no Alet |
|---|---|---|
| Sweller (1988) | esforço gasto com a ferramenta concorre com a tarefa | escopo e filtros avançados sob demanda; Modo foco |
| Cowan (2001) | cerca de quatro grupos na memória de trabalho | até quatro ações por grupo; seções em um único seletor |
| Piepenbrock et al. (2013, 2014) | revisão de texto melhor com texto escuro em fundo claro, em adultos jovens e mais velhos | modo Claro como padrão |
| Dyson e Haselgrove (2001) | linhas de cerca de 55 caracteres favorecem a leitura em tela | coluna de leitura limitada a 75 caracteres |
| Rello et al. (2016) | leitura e compreensão melhoram até 18 pontos | leitura em 18 px, ajustável até 24 px (18 pontos) |
| Burmistrov et al. (2015) | busca por ícones planos demorou o dobro da busca por ícones realistas | relevo no que se toca |
| WCAG 2.2 | contraste, uso de cor, zoom e tamanho de alvo | RNF07, RNF08 e testes abaixo |
| Card et al. (1991); Nielsen (1993) | limites de 0,1 s, 1 s e 10 s | retorno imediato, etapa visível, progresso com cancelamento |
| Amershi et al. (2019) | 18 diretrizes para interação com IA | auditoria abaixo |
| Buçinca et al. (2021) | exigir reflexão reduz a dependência excessiva da IA | avaliação própria antes do parecer; correção de citação sob demanda |
| Vasconcelos et al. (2023) | explicações ajudam quando tornam a conferência mais barata | afirmação ao lado do trecho da fonte |

## Limites das evidências

- **Burmistrov et al.:** amostra de 20 pessoas, 19 delas mulheres. O estudo compara estilos de ícone, texto e página; não testou neumorfismo. O relevo do Alet é uma extrapolação.
- **Rello et al.:** 104 participantes leram artigos da Wikipédia. A aplicação à escrita científica é uma extrapolação.
- **Buçinca et al.:** a redução foi parcial, os desenhos mais eficazes receberam as piores avaliações subjetivas, e o ganho foi maior em quem tem mais disposição para pensar. Por isso, a exigência fica só nos pontos críticos. O estudo trata de forçar a reflexão sobre a decisão; a lista de conferência é uma escolha nossa, ainda sem teste.
- **Vasconcelos et al.:** em geral, explicações não reduziram a dependência; o efeito depende do custo de conferir. Não localizamos no resumo a recomendação de evitar antropomorfização. Chamar as saídas de "sugestões" é decisão de produto.
- **Amershi et al.:** os autores pedem que as diretrizes não sejam usadas como simples lista de verificação. A tabela abaixo aponta lacunas, não atribui nota.
- **Conferência das fontes:** resumos, slides dos autores e registros bibliográficos. Os textos completos não foram lidos. Para Sweller, Cowan, Card et al. e Nielsen, valem os dados da diretriz recebida, sem nova conferência.

## Medições do protótipo

Chrome, em 26 de dezembro de 2026, na máquina de desenvolvimento.

| Verificação | Resultado |
|---|---|
| Contraste dos tokens | 544 pares nas quatro aparências, claro e escuro, sem falha. Menor contorno: 3,28:1 |
| axe-core 4.10.2 | 96 execuções no app e 8 na página inicial, sem violação |
| Teclado | ciclo completo do Manuscrito por Tab, com foco visível em todas as paradas |
| Alvos | nenhum controle do Manuscrito abaixo de 24 px |
| Zoom de 200% | sem rolagem horizontal em 640 px, equivalente a 1280 px ampliados, inclusive com leitura em 24 px |
| Linha de leitura | até 67 caracteres. Com texto e PDF lado a lado em 1280 px, de 44 a 53 |

O axe-core não confere contraste de contornos (1.4.11); essa parte vem do teste dos tokens. Leitor de tela e outros navegadores ainda não foram testados.

| Ação | Mediana | Maior valor | Faixa |
|---|---|---|---|
| Abrir citação por clique | 2,5 ms | 4,3 ms | até 100 ms |
| Abrir citação com o mouse, com espera de 50 ms | 57 ms | 61 ms | até 100 ms |
| Digitar | 3,4 ms | 6,8 ms | até 100 ms |
| Trocar para LaTeX | 10,7 ms | 13,5 ms | até 100 ms |
| Trocar Pedidos e Fontes | 5,9 ms | 21,2 ms | até 100 ms |
| Abrir comandos | 5,5 ms | 18,6 ms | até 100 ms |

Os valores vão do comando até o quadro seguinte, em 8 a 12 repetições. Compilação, auditoria, Consensus e parecer têm duração simulada, portanto não foram medidos. No produto, cada um precisa de medição própria.

## Auditoria das diretrizes de Amershi et al.

| Diretriz | Situação | No protótipo |
|---|---|---|
| G1. Deixar claro o que o sistema faz | atende | escopo no topo do painel |
| G2. Deixar claro quão bem ele faz | parcial | citações a auditar e aviso de erro; falta taxa de acerto real |
| G3. Agir no momento adequado | atende | nada é sugerido sem pedido |
| G4. Mostrar informação do contexto | atende | trecho e página da citação em foco |
| G5. Respeitar normas sociais | parcial | linguagem neutra; falta validar com pesquisadores |
| G6. Reduzir vieses sociais | não avaliado | depende do modelo e das fontes |
| G7. Facilitar o acionamento | atende | botão, pedido livre e comandos |
| G8. Facilitar a dispensa | atende | Rejeitar e Cancelar, em um clique |
| G9. Facilitar a correção | atende | Editar e Desfazer por trecho |
| G10. Limitar o serviço na dúvida | atende | bloqueio de citação sem suporte e referência não confirmada |
| G11. Explicar por que agiu assim | atende | motivo, fonte e trecho em cada sugestão |
| G12. Lembrar interações recentes | parcial | pedidos ficam no navegador |
| G13. Aprender com o uso | ausente | sem personalização |
| G14. Adaptar com cautela | não se aplica | nada se adapta sozinho |
| G15. Permitir avaliação detalhada | ausente | falta registrar o motivo da rejeição |
| G16. Mostrar consequências das ações | atende | custo antes de começar e versão antes e depois |
| G17. Oferecer controles gerais | parcial | escopo e Consensus; faltam preferências de IA na conta |
| G18. Avisar sobre mudanças | ausente | falta aviso de troca de modelo ou de capacidade |

## Antes de aprovar uma tela

1. Os pares de cor passam no teste dos tokens, e o axe-core não aponta violação.
2. Todo controle tem 24 px ou mais, funciona por teclado e resiste ao zoom de 200%.
3. Cada ação foi medida e tem o retorno da sua faixa de tempo.
4. As lacunas acima foram revistas, e os pontos críticos exigem reflexão da pessoa.
5. Afirmações sobre desempenho das pessoas dependem de teste com usuários.

## Referências

- AMERSHI, S. et al. Guidelines for human-AI interaction. *CHI 2019*. https://doi.org/10.1145/3290605.3300233
- BUÇINCA, Z.; MALAYA, M. B.; GAJOS, K. Z. To trust or to think. *Proc. ACM Hum.-Comput. Interact.*, 5, CSCW1, 2021. https://doi.org/10.1145/3449287
- BURMISTROV, I. et al. Flat design vs traditional design: comparative experimental study. *INTERACT 2015*, p. 106-114. https://doi.org/10.1007/978-3-319-22668-2_10
- CARD, S. K.; ROBERTSON, G. G.; MACKINLAY, J. D. The information visualizer. *CHI 1991*.
- COWAN, N. The magical number 4 in short-term memory. *Behavioral and Brain Sciences*, 24(1), p. 87-114, 2001.
- DYSON, M. C.; HASELGROVE, M. The influence of reading speed and line length on the effectiveness of reading from screen. *Int. J. Human-Computer Studies*, 54(4), p. 585-612, 2001.
- NIELSEN, J. *Usability engineering*. 1993.
- PIEPENBROCK, C. et al. Positive display polarity is advantageous for both younger and older adults. *Ergonomics*, 56(7), p. 1116-1124, 2013. https://doi.org/10.1080/00140139.2013.790485
- PIEPENBROCK, C.; MAYR, S.; BUCHNER, A. *Ergonomics*, 57(11), 2014. https://doi.org/10.1080/00140139.2014.948496
- RELLO, L.; PIELOT, M.; MARCOS, M.-C. Make it big! *CHI 2016*, p. 3637-3648.
- SWELLER, J. Cognitive load during problem solving. *Cognitive Science*, 12(2), p. 257-285, 1988.
- VASCONCELOS, H. et al. Explanations can reduce overreliance on AI systems during decision-making. *Proc. ACM Hum.-Comput. Interact.*, 7, CSCW1, art. 129, 2023. https://doi.org/10.1145/3579605
- W3C. *Web Content Accessibility Guidelines 2.2*. https://www.w3.org/TR/WCAG22/
