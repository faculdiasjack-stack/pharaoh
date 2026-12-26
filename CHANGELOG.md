# Histórico de versões

## 1.0.0 (26/12/2026)

Primeira versão de lançamento.

### Conferir o arquivo

SHA-256 do `Pharaoh.exe`: `0873e38be574f91b9cd3b093c03eb5750b76e8eb71a7c894efb7cc0da8d7e072`

### O que ela traz
- Separação em "Voz e Instrumentos" ou Personalizada, com as faixas acendendo ao vivo e a porcentagem de cada uma.
- Arquivos do PC, links do YouTube e do Spotify e fila de músicas.
- Tela inicial com recentes, pesquisa, filtros e abas.
- Metrônomo inteligente, tempo e tom, treino que acelera, partes da música, contagem inicial e "O que você vai tocar?".
- Linha "Bateria inteira", que controla todas as peças de uma vez.
- Exportação de mixagem, faixas, cifras e vídeo.

### Corrigido em relação às versões de teste
- Um link que falhava ou era parado travava o programa até reiniciar.
- O programa podia fechar sozinho ao abrir ou ao montar a tela de uma música.
- Fechar a janela logo ao abrir deixava o programa preso, sem janela.
- Falta de espaço ou de conexão no meio da fila agora pausa a fila, em vez de perder as músicas.
- Exportação cancelada não deixa mais arquivos pela metade.

### Melhorado
- A busca de batidas devolve cerca de 690 MB de memória ao terminar (medido numa música de 6:20).
- Os modelos saem da memória quando a fila acaba.
- Abrir o programa de novo mostra a janela que já está aberta.
