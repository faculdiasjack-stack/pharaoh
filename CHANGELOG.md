# Histórico de versões

## 1.0.0 (27/12/2026)

Primeira versão de lançamento. Substitui o instalador de 26/12/2026, que tinha o mesmo número: quem usa aquele deve rodar este por cima, e as músicas e os ajustes continuam. Com placa AMD, Intel ou RTX 50, leia antes o item "Saiu", no fim.

### Conferir o arquivo

SHA-256 do `Pharaoh.exe`: `a3c0dbad09b22ae54d5ce9c50fd538c980273c2ecc0832dda13b07347cb04e64`

### O que ela traz
- Separação em "Voz e Instrumentos" ou Personalizada, com as faixas acendendo ao vivo e a porcentagem de cada uma.
- Arquivos do PC, links do YouTube e do Spotify e fila de músicas.
- Tela inicial com recentes, pesquisa, filtros e abas.
- Metrônomo inteligente, tempo e tom, treino que acelera, partes da música, contagem inicial e "O que você vai tocar?".
- Linha "Bateria inteira", que controla todas as peças de uma vez.
- Exportação de mixagem, faixas, cifras e vídeo.

### O que mudou em relação ao instalador de 26/12/2026

**Independente.** O instalador já traz o motor, feito a partir do Ultimate Vocal Remover 6, e não precisa mais dele instalado.

**Mais rápido e mais leve.** Medido no mesmo PC (GTX 1650 de 4 GB, Ryzen 5 5600G, 8 GB de RAM):

| | Antes | Agora |
| :-- | :-- | :-- |
| Memória com o programa parado | 834 MB | cerca de 170 MB |
| Abrir, da segunda vez em diante | 5,5 s | cerca de 3 s |
| Mudar o tom, do clique até ouvir | cerca de 25 s | menos de 2 s |
| Exportar 8 faixas em MP3 | 29,8 s | 12,5 a 17,7 s |
| Trocar as cores ou o tamanho | 4 a 4,7 s | 0,7 a 1,4 s |

O resultado da separação é o mesmo: numa música de teste com todas as opções marcadas e o sorteio do modelo do baixo travado, as 18 faixas saíram idênticas.

**Corrigido**
- Fechar o programa no meio da análise de uma música às vezes dava erro.
- O botão de reiniciar da caixa de erro não abria o programa de novo.
- O instalador agora confere o espaço em disco antes de trocar a versão anterior.

**Saiu**
- O uso de placas AMD e Intel. Nelas, a separação passa a ser feita pelo processador.
- O suporte à linha RTX 50. O instalador avisa e não instala nada.
