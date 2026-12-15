# GPU × software na Flotilha — gerado por analise/regerar.py

MotionMark fixo, cliente CDP, cache quente. Rodadas íntegras: 46 de 48. ± = IC 95%.

## Custo fixo e por sessão

| Célula | processador fixo (núcleos) | processador por sessão (núcleos) | memória A por sessão (MiB) | memória de vídeo fixa (MiB) | memória de vídeo por sessão (MiB) | pontos |
|---|---|---|---|---|---|---|
| software (chrome:dev) | 1.374 ± 0.699 | 0.632 ± 0.245 | 425 ± 10 | 0 ± 0 | 0 ± 0 | 22 |
| GPU (chrome:gpu) | 0.848 ± 0.499 | 0.713 ± 0.165 | 479 ± 5 | 6 ± 4 | 88 ± 1 | 24 |

## Diferença GPU − software no custo por sessão

| Grandeza | diferença |
|---|---|
| processador (núcleos) | +0.081 ± 0.286 |
| processador da VM (núcleos) | +0.090 ± 0.284 |
| memória A (MiB) | +54 ± 10 |

## Processador por tipo de processo, por sessão (inclinação, núcleos)

| Tipo | software (chrome:dev) | GPU (chrome:gpu) |
|---|---|---|
| gpu-process | 0.4812 | 0.3544 |
| renderer | 0.0652 | 0.2016 |
| Xvfb | 0.0280 | 0.0917 |
| chrome | 0.0291 | 0.0341 |
| utility | 0.0089 | 0.0097 |
| zygote | 0.0008 | 0.0009 |
| podman.service | 0.0007 | 0.0008 |

## Quadros por segundo e GPU por n (mediana entre repetições; mínimo entre sessões)

Processador por quadro: núcleos ocupados pela grade (cpu.stat) divididos pelos quadros por segundo entregues por todas as
sessões (n × mediana por sessão), em milinúcleos por quadro/s, por rodada; mediana entre repetições. Normaliza o
processador pelo trabalho entregue, já que o processador satura nas duas células (decisão do autor, 26/out/2026).

| Célula | n | quadros/s (mediana) | quadros/s (pior sessão) | processador por quadro/s (milinúcleos) | memória de vídeo (MiB) | memória de vídeo máxima (MiB) | uso da GPU (%) |
|---|---|---|---|---|---|---|---|
| software (chrome:dev) | 1 | 37.7 | 37.5 | 77 | 0 | 0 | 0 |
| software (chrome:dev) | 2 | 21.8 | 21.3 | 80 | 0 | 0 | 0 |
| software (chrome:dev) | 3 | 14.8 | 14.1 | 82 | 0 | 0 | 0 |
| software (chrome:dev) | 4 | 11.0 | 10.8 | 84 | 0 | 0 | 0 |
| software (chrome:dev) | 5 | 8.8 | 8.4 | 84 | 0 | 0 | 0 |
| GPU (chrome:gpu) | 1 | 59.7 | 59.6 | 28 | 102 | 105 | 27 |
| GPU (chrome:gpu) | 2 | 57.7 | 57.2 | 27 | 180 | 215 | 36 |
| GPU (chrome:gpu) | 3 | 43.5 | 41.9 | 28 | 269 | 296 | 43 |
| GPU (chrome:gpu) | 4 | 32.0 | 31.0 | 29 | 359 | 381 | 42 |
| GPU (chrome:gpu) | 5 | 25.2 | 23.2 | 29 | 443 | 469 | 40 |

## Rodadas com a memória de vídeo a 95% ou mais do total da placa

- nenhuma

## Renderizadores vistos (WebGL, por célula)

- ng-cdp: ANGLE (Mesa, llvmpipe (LLVM 19.1.7 128 bits), OpenGL 4.5)
- ng-cdp-gpu: ANGLE (NVIDIA Corporation, <placa-de-video>/PCI/SSE2, OpenGL 4.5.0)

## Rodadas fora do ajuste

- 2026-11-11/motionmark/ng-cdp/quente-n4-r4 (True; 3/4)
- 2026-11-11/motionmark/ng-cdp/quente-n5-r3 (True; 4/5)
