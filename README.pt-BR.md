# VIctory numa RX 7900 XTX

*Tradução para o português do Brasil do [README.md](README.md). Em caso de diferença, vale a versão em inglês.*

Um fork do [VIctory](https://github.com/Marvisak/VIctory), uma camada de
compatibilidade que roda um título de Xbox Series nativamente no Windows, a
partir de arquivos fornecidos pelo próprio usuário.

## O objetivo

**30 fps estáveis ou mais sem ray tracing e, depois disso, a maior taxa de
quadros e os menores tempos de quadro que o PC permitir**, primeiro numa AMD
RX 7900 XTX e em PCs com 32 GB (mais tarde 16 GB) de RAM.

O caminho até lá é **portar, não emular**: modificar o renderizador do título
para que ele se comporte como um renderizador de PC, em vez de a camada vigiar
e copiar a memória compartilhada do console a cada quadro. Os shaders são
traduzidos com antecedência para um repositório versionado que é mantido entre
builds. O ray tracing continua opcional e desligado por padrão. A imagem vem
depois da taxa de quadros: texturas que aparecem atrasadas e iluminação clara
ou escura demais ao entrar em ambientes fechados são os próximos da fila.

**Este repositório não contém nenhum arquivo, código ou asset do jogo.** Você
precisa da sua própria cópia do jogo. Ele não é afiliado nem endossado pela
desenvolvedora ou pela distribuidora do jogo.

## Situação atual (26/11/2026)

As medições abaixo vêm de um PC com Windows 11, Intel i9-12900K, 64 GB de RAM
e uma Radeon RX 7900 XTX (24 GB de memória de vídeo dedicada). O ray tracing
estava desligado nessas execuções.

| | |
|---|---|
| Rua da cidade, perfil Series S, patches de renderização 1, 2, 5, 6 e 7 ligados | cerca de 45 ms por quadro (cerca de 22 fps; 44,9 ms na execução merge-5) |
| O mesmo, patches 1, 2, 5 e 6 | 45,6 ms, p95 47 ms |
| O mesmo, patches 1, 2 e 5 | 47,3 ms (cerca de 21 fps), p95 49 ms |
| Perfil Series X, patches 1+2 | cerca de 53 ms (cerca de 19 fps) |
| Mesma cena antes dos patches | 57–75 ms (13–17 fps) |
| Shaders usados pelo título que são traduzidos | todos (25.790 de 25.985; o restante são geometry shaders não usados) |
| Memória | cerca de 30 GB de memória privada e 10,5 GB de VRAM: **64 GB de RAM recomendados** por enquanto |

Três dias antes, nas mesmas cenas, o projeto começou em 280 ms por quadro. O
que limita o quadro agora é a única thread que envia o trabalho do título para
a placa (cerca de 40 ms); a placa em si precisa de cerca de 36 ms e agora fica
uns 7 ms por quadro esperando, sem nada na fila.

### Relatos de outras GPUs

| GPU e build | O que o colaborador observou |
|---|---|
| Radeon RX 9060 XT (16 GB), `cd8dfc0` com mudanças locais | No mesmo interior, perfil Series X, em 1080p, o jogo teve média de 19,8 fps com ray tracing desligado e 15,6 fps com ele ligado. A iluminação indireta mostrou manchas brancas e borrões escuros. [Configurações e resultados](https://github.com/Belobug/VIctory-Belobug-AMD/issues/313) |
| GeForce RTX 3090 (24 GB), `a-publier@cd8dfc0` | A prisão foi renderizada. Duas execuções aquecidas no perfil Series S tiveram média de 545 e 532 ms por quadro. O colaborador relatou 10,0 e 10,2 GB de VRAM nessas execuções. [Configurações e resultados](https://github.com/Belobug/VIctory-Belobug-AMD/issues/333) |
| Intel Arc B580 (12 GB), revisão não informada | A inicialização e a navegação inicial pelos menus funcionaram. Mais interação nos menus deixou tudo lento, cerca de 0,7 fps, até o dispositivo D3D12 ser removido. [Relato do crash](https://github.com/Belobug/VIctory-Belobug-AMD/issues/98) |

Os 10,5 GB de VRAM na tabela da RX 7900 XTX são o uso informado naquela execução.
O uso de memória e o tempo de quadro dependem da cena e das configurações. As
[notas de ray tracing](docs/fork-ray-tracing.md) descrevem quais caminhos de
iluminação rodam e os problemas de renderização que ainda existem.

### Patches de renderização (desligados por padrão enquanto são testados)

| Opção | O que faz |
|---|---|
| `VICTORY_PORT_CONSTANTS=1` | O heap de constantes de 174 MB do título é lido pela placa onde o título o escreve: sem uploads, sem preenchimentos |
| `VICTORY_PORT_DESCRIPTORS=1` | As gravações do título nas tabelas de descritores são modificadas (com verificação byte a byte) para informar os slots que escrevem, em vez de varrer ~600.000 slots por quadro |
| `VICTORY_PORT_CBV=1` | Os shaders traduzidos leem os constant buffers no lugar, como bytes brutos (~22.000 preenchimentos por quadro caem para zero; −4,7 ms) |
| `VICTORY_PORT_GUARD=1` | O lock das proteções de escrita é compartilhado entre faults e atualizações, com uma reserva por bloco de 64 KiB; o planejamento do envio roda em paralelo (esperas das threads do título de 29 ms para ~2 ms por quadro; −2 ms) |
| `VICTORY_PORT_JOURNAL=1` | Os registros dos heaps são pedidos no momento do submit do título, e as anotações do journal são divididas em 64 partes, cada uma com seu próprio lock (esperas da thread de submit de ~5 ms + 1 ms para ~0,3 ms; −1 a −3 ms) |

### Outras opções

| Opção | O que faz |
|---|---|
| `--console series-s` | O perfil Series S: saída em 1080p, cerca de 5 ms mais rápido, imagem mais suave |
| `VICTORY_OUTPUT=1920x1080` | O próprio título renderiza nesse tamanho de saída (perfil Series X; cerca de 16 ms a menos de tempo de placa) |
| `VICTORY_FRAME_INTERVAL_MS=16.667` | Permite que o título passe de 30 fps (menus e vídeos chegam a 60; o relógio do jogo continua correto) |
| `VICTORY_AMBIENT_SETTLE` | Velocidade com que a luz se ajusta ao entrar em ambientes fechados (ligado por padrão, `250,3`; `0` desliga) |
| `VICTORY_TEXTURE_STORE=1` | Texturas convertidas mantidas entre execuções (por enquanto custa cerca de 8 ms por quadro: desligado) |
| `VICTORY_KBM_GTA=1` | Mapeamento opcional de teclado e mouse no estilo do GTA V de PC sobre o controle simulado: `F2` ou `` ` `` (`~`) liga e desliga o mouse-look e esconde o cursor enquanto travado (`Esc`/`P`/perda de foco destrava e mostra de novo), botão esquerdo/direito = RT/LT, botão do meio/`C` = R3, `Shift` = A, `Espaço` = X, `R` = B, `F` = Y, `Tab` = LB, `Q` = RB, `Ctrl` = L3, `E` = direcional para a direita, `V` = View. Ajuste com `VICTORY_MOUSE_SENS` (padrão `1.0`) e `VICTORY_MOUSE_INVERT_Y=1` (ou passe via `scripts\play.ps1 -More @{VICTORY_KBM_GTA='1'}`) |

Problemas conhecidos:

- Árvores, placas e objetos distantes piscam em alguns lugares.
- A iluminação fica clara ou escura demais ao entrar em ambientes fechados, até
  o título rodar por um tempo; cômodos com pouca luz direta ficam escuros demais
  sem `-RayTracing`.
- Texturas do que acabou de entrar no campo de visão aparecem atrasadas enquanto
  o título faz streaming.
- A primeira execução de uma build nova engasga enquanto o driver cria os
  pipelines (`victory warm` cria esses pipelines antes).
- Gravar um quadro dentro do mundo faz o watchdog do próprio título encerrá-lo.

## Como executar

Você precisa de Windows 10/11 x64, um processador com AVX2, uma GPU Direct3D 12
com shader model 6.6 e mesh shaders, Rust (a versão do toolchain é fixa), as
MSVC build tools e o seu próprio dump do título.

```powershell
git clone https://github.com/Belobug/VIctory-Belobug-AMD
cd VIctory-Belobug-AMD
copy victory.example.toml victory.toml      # depois configure seus caminhos, fora desta pasta
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <caminho do executável da sua cópia>
```

`scripts\play.ps1 -Safe` deixa de fora os métodos mais novos e mais rápidos;
use primeiro quando algo der errado. `-RayTracing` liga a iluminação indireta
com ray tracing do próprio título.

O launcher pede diagnósticos leves de remoção de dispositivo (DRED) por padrão
com `-Build diag`. O DRED exige `--features diagnostics`. Para um binário de
release compilado com esse recurso, peça o DRED com
`-Build release -More @{VICTORY_D3D12_DRED='light'}`.

Para o FSR 4.1.2 de PC, defina `[paths].fidelityfx_dir` no `victory.toml` ou
`VICTORY_FIDELITYFX_DIR` para a pasta que contém a
`amd_fidelityfx_upscaler_dx12.dll` assinada da AMD. Use o upscaler DirectX 12
de `Kits/FidelityFX/signedbin`. [AMD FSR SDK 2.4.0](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/tree/v2.4.0/Kits/FidelityFX/signedbin)

O SDK da AMD oferece o FSR 4.1.2 só para algumas placas. Quando não oferece, o
FSR 3.1 mais recente disponível é usado no lugar, e o log informa isso; a
imagem dele é diferente da do FSR 4. Quando não oferece nenhum dos dois, a
execução para antes de o título começar e informa as versões oferecidas.

`scripts\play.ps1 -Exe <caminho> -Fsr4K quality` seleciona entrada de
2560×1440 para o perfil retail 1.0.2.1 Series X 4K SDR. `balanced` seleciona
2258×1270 e `performance` seleciona 1920×1080. Os três geram saída em
3840×2160. Com `victory run` diretamente, defina `VICTORY_FSR_4K` com o nome
do preset. O log informa o provedor na criação do contexto e os tamanhos reais
de entrada e saída no primeiro dispatch temporal bem-sucedido. O perfil do
título e a ponte para o FidelityFX de PC foram portados de
[DexNom/VIctory](https://github.com/DexNom/VIctory/commit/ab34a8b21477c94da2a6cf07249138e8bc84602e).

Em PCs com gráficos híbridos, as verificações de pipeline em execução e
offline preferem um adaptador de alto desempenho com Shader Model 6.6. O
runtime registra no log o nome do adaptador, os IDs PCI de fabricante e
dispositivo e a VRAM dedicada. Defina `VICTORY_D3D12_ADAPTER` com um índice
DXGI (começando em zero) ou parte do nome do adaptador para escolhê-lo
explicitamente. Com o launcher, passe `-More @{VICTORY_D3D12_ADAPTER='NVIDIA'}`.

Antes da primeira execução, com antecedência (os dois podem ser interrompidos e
continuados depois):

```powershell
target\diag\victory.exe shaders <os arquivos de shaders>   # todos os shaders traduzidos, leva minutos
target\diag\victory.exe warm --used                        # pipelines usados em execuções anteriores, para um driver ou build novos
```

Comandos, opções de depuração e a descrição original do upstream:
[docs/README-fxceless.md](docs/README-fxceless.md). Cada opção `VICTORY_...`
está descrita num comentário no ponto do código onde é lida.

## O que muda neste fork

Resumindo; os motivos e as medições estão em [docs/findings.md](docs/findings.md).

- **As chamadas de command list são registradas, não executadas, nas threads do
  título** (`VICTORY_THIN`): oito threads nossas fazem a tradução.
- **Os envios são preparados por uma thread nossa e reunidos**
  (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`), e o que pode ser dividido
  entre threads é dividido: atualizações, comparações (AVX2), registros de
  descritores, aterrissagens.
- **O que os shaders escreveram volta ao lado das proteções de escrita**, pelas
  dwords que mudaram, numa thread própria (`VICTORY_RELAY`, `VICTORY_LAND`).
- **Preenchimentos de buffer que precisam de bytes que ainda estão na placa são
  feitos na própria placa** (`VICTORY_CARD_STEPS`), em vez de esperar por ela.
- **As escritas do título são capturadas de forma mais barata**: uma única view
  aberta no fault, blocos que ficam em repouso, pontos no código do título que
  verificam antes de escrever.
- **As texturas sobem numa fila de cópia própria** e um slot só mostra uma
  textura depois que o upload dela terminou, o que também acabou com uma perda
  de dispositivo que acontecia a cada 15 minutos mais ou menos.
- **Os barcos flutuam**: texturas que os shaders escrevem e que a CPU do título
  lê voltam para a memória do título (de fxceless e Geckomacabre, ligado por
  padrão aqui).
- **Gravação e replay de quadros**, com tempos por passada e variantes de shader
  comparadas passo a passo ([docs/replay.md](docs/replay.md)).

## Créditos

Esta é uma árvore de trabalho de outras pessoas, com mais coisas por cima. O
histórico foi mantido, e commits trazidos de outros lugares citam o commit e o
autor.

- **[VIctory](https://github.com/Marvisak/VIctory)**, de Marvisak e seus
  colaboradores: o loader, os serviços de runtime, o back end Direct3D 12 e o
  recompilador de shaders.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: o fork
  de onde este partiu, e as pessoas cujos pull requests ele traz.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: correções de ray
  tracing, gradientes de cubemap, texturas esparsas.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  a ideia da luz ambiente, workers de pipeline e trabalho de romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: a proteção
  sobre todas as views de uma página (com Spexivus, joroyt e tightfall) e as
  leituras de Joshua Odom na memória do título.
- **Geckomacabre** e **cxy0072019-sketch**: a leitura de texturas de volta.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) foi consultado para
  entender como o mesmo título se comporta em outra camada; nenhum código dele
  está aqui.
- As mudanças deste fork foram feitas com [Claude Code](https://claude.com/claude-code).

## Licença

GPL-3.0-or-later, como o VIctory. Veja [LICENSE](LICENSE); o único arquivo que
não é coberto está indicado em [docs/asset-policy.md](docs/asset-policy.md).
