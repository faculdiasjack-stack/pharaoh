<p align="center">
  <img src="imagens/capa.png" alt="Pharaoh: separe os instrumentos de qualquer música e toque junto">
</p>

<p align="center">
  <b>Versão 1.0.1</b> · Windows 10 e 11 (64 bits) · Em português · Gratuito
</p>

<h3 align="center">
  <a href="../../releases/latest">Baixar o Pharaoh</a>
</h3>

<p align="center">
  <a href="#o-que-ele-faz">O que ele faz</a> ·
  <a href="#instalação">Instalação</a> ·
  <a href="#requisitos">Requisitos</a> ·
  <a href="#como-usar">Como usar</a> ·
  <a href="#perguntas-frequentes">Perguntas</a> ·
  <a href="#créditos-e-licenças">Créditos</a>
</p>

---

O Pharaoh recebe uma música, do seu PC ou de um link, e separa voz, baixo, guitarra, violão, teclas e bateria em faixas próprias. Tudo abre num player em que você silencia, isola, muda o tom e treina no andamento que quiser. A separação roda no seu computador: a música não é enviada a nenhum servidor.

![Tela de uma música separada em faixas](imagens/musica.png)

## O que ele faz

### Separa a música em faixas

- **Voz e Instrumentos:** duas faixas, o caminho rápido para karaokê e voz a capela.
- **Separação Personalizada:** você marca o que quer em faixas próprias. O que não for marcado vai para a faixa "Outros".

| Grupo | O que dá para separar |
| :-- | :-- |
| **Voz** | Vocais juntos, primeira e segunda voz, vocais de apoio |
| **Trastes** | Baixo, guitarras, violões |
| **Teclados** | Piano, teclado |
| **Bateria** | Inteira, ou em peças: bumbo, caixa, toms, chimbal, crash e ride |

<p align="center">
  <img src="imagens/separacao.png" width="720" alt="Janela da Separação Personalizada">
</p>

### Mostra o trabalho acontecendo

Cada faixa acende quando fica pronta e já pode ser ouvida, enquanto as outras ainda estão sendo separadas. Também dá para pôr várias músicas na fila: nesse caso, cada música entra na lista quando termina inteira.

![Separação em andamento, com parte das faixas já prontas](imagens/ao-vivo.png)

### Ajuda a tocar e a estudar

| Ferramenta | Para quê |
| :-- | :-- |
| **O que você vai tocar?** | Escreva "sou baixista" e a faixa do baixo é silenciada. |
| **Tempo e tom** | Muda o andamento, o tom e a afinação. O som novo toca na hora. |
| **Treino que acelera** | Repete um trecho, devagar no começo e mais rápido a cada volta. |
| **Metrônomo inteligente** | Os cliques seguem as batidas da própria gravação. |
| **Contagem inicial** | De 1 a 16 cliques antes de a música começar. |
| **Partes da música** | Marca onde a música muda, para ir direto a um trecho ou repeti-lo. |
| **Bateria inteira** | Volume, mudo e solo de todas as peças de uma vez. |

![Painel de tempo e tom aberto sobre a música](imagens/tempo-e-tom.png)

### Exporta do jeito que você precisa

A mixagem ou as faixas em MP3, WAV, FLAC, M4A e OGG, as cifras em PDF ou texto e um vídeo em MP4.

<p align="center">
  <img src="imagens/exportar.png" width="420" alt="Janela Exportar">
</p>

### Guarda as suas músicas

As músicas separadas ficam na tela inicial, com capa, BPM, tom e duração. Dá para pesquisar, filtrar, ordenar e abrir várias em abas.

![Tela inicial com as músicas separadas](imagens/inicio.png)

<sub>As músicas, os artistas e as capas das imagens foram inventados para esta página.</sub>

## Instalação

1. Abra a página de [lançamentos](../../releases/latest) e baixe o `Pharaoh.exe` (cerca de 2 GB).
2. Abra o arquivo. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**. O aviso aparece porque o programa não tem assinatura digital, que é paga.
3. Siga o instalador com a internet ligada. Ele traz o motor de separação e baixa sete modelos (2,48 GB).

Não é preciso instalar mais nada. Se o Ultimate Vocal Remover 6 já estiver no PC, ele não é alterado.

**Para atualizar,** rode o instalador novo por cima. As músicas e os ajustes continuam.

## Requisitos

| | |
| :-- | :-- |
| **Sistema** | Windows 10 ou 11, 64 bits |
| **Memória (RAM)** | 8 GB, como no PC dos testes. Com menos, não foi testado. |
| **Placa de vídeo** | De preferência, NVIDIA da linha GTX 900 até a RTX 40, com o driver atualizado |
| **Espaço para instalar** | 8 GB livres no disco do Windows, além do arquivo baixado |
| **Espaço para separar** | 14 GB livres no disco do Windows durante uma Separação Personalizada. Uma música de 5 minutos pede 15,5 GB. |

| Placa | O que acontece |
| :-- | :-- |
| NVIDIA da linha GTX 900 até a RTX 40 | A placa faz a separação. Testado numa GTX 1650 de 4 GB; as outras ainda não foram testadas. |
| NVIDIA mais antiga, AMD, Intel ou sem placa | Funciona pelo processador, bem mais devagar. O instalador avisa, menos no caso da NVIDIA antiga. |
| NVIDIA RTX 50 | Ainda não funciona. O instalador avisa e não instala nada. |

### Quanto tempo leva

Medido num PC com GTX 1650 de 4 GB, Ryzen 5 5600G e 8 GB de RAM:

| Tarefa | Tempo |
| :-- | :-- |
| "Voz e Instrumentos", 24 s de música | cerca de 1 minuto |
| "Voz e Instrumentos", 10 s de música, sem usar a placa | cerca de 2 minutos e meio |
| Todas as opções marcadas, 48 s de música | cerca de 6 minutos |
| Mudar o tom de uma música, do clique até ouvir | menos de 2 segundos |

Um vídeo aberto no navegador disputa a placa e pode mais que dobrar o tempo da separação.

## Como usar

1. Clique em **+ Adicionar** e escolha um arquivo do computador, um link do YouTube ou do Spotify, ou uma pasta de faixas já separadas.
2. Escolha **Voz e Instrumentos** ou **Separação Personalizada**.
3. Ouça as faixas conforme ficam prontas. Quando a separação termina, todas as ferramentas ficam disponíveis, como **Tempo e tom** e **Exportar**.

| Atalho | Ação |
| :-- | :-- |
| `Ctrl+T` | Adicionar música |
| `Ctrl+Tab` | Próxima aba |
| `Ctrl+W` | Fechar a aba |
| `F11` | Tela cheia |

## Perguntas frequentes

<details>
<summary><b>As minhas músicas vão para a internet?</b></summary>

Não. A separação acontece no seu PC, e o programa não envia estatísticas de uso. A internet é usada para:

- instalar;
- ler links e baixar as músicas deles. Num link do Spotify, o nome da música e o do artista são pesquisados no YouTube;
- atualizar o programa que faz esse download, quando ele falha;
- ver, ao abrir, se há uma versão nova nesta página. O programa não manda nenhum dado seu, mas o GitHub vê o seu endereço de internet (IP), como todo site.
</details>

<details>
<summary><b>O tom ou o BPM saiu errado. E agora?</b></summary>

BPM, tom e cifras são estimados pelo som e podem errar. No **⋮** ao lado do nome da música, dá para escolher o tom certo e trocar o BPM pela metade ou pelo dobro.
</details>

<details>
<summary><b>Por que a exportação espera depois de mudar o tom?</b></summary>

O som novo toca na hora numa versão rápida, enquanto a versão completa é preparada. A exportação usa sempre a completa.
</details>

<details>
<summary><b>O que acontece com a fila se eu fechar o programa?</b></summary>

Ela é esvaziada. As músicas já separadas continuam guardadas. Com uma separação em andamento, o programa pede para você clicar em **Parar** antes de fechar.
</details>

<details>
<summary><b>O Pharaoh se atualiza sozinho?</b></summary>

Não. Quando sai uma versão nova, ele avisa, e o menu de Ajustes ganha um item que abre a página para baixar. Rode o instalador novo por cima.
</details>

<details>
<summary><b>Onde ficam os meus dados, e como apago tudo?</b></summary>

- **Músicas separadas:** na pasta que você escolheu. Para ver qual é, abra os Ajustes e clique em "Abrir a pasta das músicas".
- **Lista, capas, ajustes, cópias das faixas e registro de erros:** em `%APPDATA%\Pharaoh`. O registro fica só no seu PC, ocupa cerca de 10 MB, no máximo, e pode ter nomes de pastas e de músicas. Leia antes de mandar a alguém.

Desinstalar tira o programa e os modelos e deixa as duas pastas acima. Para apagar tudo, apague-as depois.
</details>

<details>
<summary><b>Como sei que o arquivo é o original?</b></summary>

Baixe só desta página. Para conferir, abra o PowerShell na pasta do arquivo e rode `Get-FileHash .\Pharaoh.exe`. O resultado precisa ser igual ao SHA-256 que está na página do lançamento.
</details>

## Uso responsável

Use só músicas suas, livres ou com autorização. Os termos do YouTube, em geral, não permitem baixar o conteúdo. Do Spotify, o programa lê só os dados da música; o áudio vem do YouTube. Os termos do Spotify também valem para quem usa os links dele.

## Créditos e licenças

O Pharaoh é feito sobre o [Ultimate Vocal Remover 6](https://github.com/Anjok07/ultimatevocalremovergui), de Anjok07 e colaboradores (licença MIT). Não é um produto oficial do UVR nem tem o apoio da equipe dele.

Não venda o Pharaoh nem o publique com outro nome. Os modelos que separam a bateria em peças só permitem **uso não comercial**. A lista completa de autores e licenças está em [CREDITOS.md](CREDITOS.md), e o histórico, em [CHANGELOG.md](CHANGELOG.md).
