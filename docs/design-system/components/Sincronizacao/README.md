# Sincronizacao

Área de sincronização, com progresso integrado e contagem real.

- O progresso conta arquivos concluídos. Nunca simule avanço.
- "Cancelar" interrompe os próximos envios e mantém os concluídos.
- Remoções pedem confirmação, com a lista de arquivos.
- Estados: vazia, em dia, enviando e com falhas.
- Quem usa fornece as contagens, o estado e as ações.

[Exemplo](preview.html)
