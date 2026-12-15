# GPU × software na Flotilha — gerado por analise/regerar.py

MotionMark fixo, cliente CDP, cache quente. Rodadas íntegras: 46 de 48. ± = IC 95%.

## Custo fixo e por sessão

| Célula | processador fixo (núcleos) | processador por sessão (núcleos) | memória A por sessão (MiB) | memória de vídeo fixa (MiB) | memória de vídeo por sessão (MiB) | pontos |
|---|---|---|---|---|---|---|
| software (chrome:dev) | 1.348 ± 0.693 | 0.604 ± 0.226 | 429 ± 10 | 0 ± 0 | 0 ± 0 | 22 |
| GPU (chrome:gpu) | 0.840 ± 0.496 | 0.718 ± 0.164 | 482 ± 6 | 6 ± 4 | 88 ± 1 | 24 |

## Diferença GPU − software no custo por sessão

| Grandeza | diferença |
|---|---|
| processador (núcleos) | +0.114 ± 0.271 |
| processador da VM (núcleos) | +0.123 ± 0.270 |
| memória A (MiB) | +53 ± 11 |

## Processador por tipo de processo, por sessão (inclinação, núcleos)

| Tipo | software (chrome:dev) | GPU (chrome:gpu) |
|---|---|---|
| gpu-process | 0.4534 | 0.3579 |
| renderer | 0.0609 | 0.2021 |
| Xvfb | 0.0269 | 0.0925 |
| chrome | 0.0301 | 0.0286 |
| utility | 0.0074 | 0.0086 |
| podman.service | 0.0034 | 0.0053 |
| zygote | 0.0009 | 0.0009 |

## Quadros por segundo e GPU por n (mediana entre repetições; mínimo entre sessões)

Processador por quadro: núcleos ocupados pela grade (cpu.stat) divididos pelos quadros por segundo entregues por todas as
sessões (n × mediana por sessão), em milinúcleos por quadro/s, por rodada; mediana entre repetições. Normaliza o
processador pelo trabalho entregue, já que o processador satura nas duas células (decisão do autor, 26/out/2026).

| Célula | n | quadros/s (mediana) | quadros/s (pior sessão) | processador por quadro/s (milinúcleos) | memória de vídeo (MiB) | memória de vídeo máxima (MiB) | uso da GPU (%) |
|---|---|---|---|---|---|---|---|
| software (chrome:dev) | 1 | 37.8 | 37.7 | 77 | 0 | 0 | 0 |
| software (chrome:dev) | 2 | 21.8 | 21.4 | 80 | 0 | 0 | 0 |
| software (chrome:dev) | 3 | 15.2 | 14.7 | 80 | 0 | 0 | 0 |
| software (chrome:dev) | 4 | 11.2 | 10.3 | 83 | 0 | 0 | 0 |
| software (chrome:dev) | 5 | 8.8 | 8.2 | 84 | 0 | 0 | 0 |
| GPU (chrome:gpu) | 1 | 59.5 | 59.5 | 28 | 101 | 105 | 25 |
| GPU (chrome:gpu) | 2 | 57.6 | 57.3 | 27 | 179 | 205 | 37 |
| GPU (chrome:gpu) | 3 | 44.0 | 42.1 | 28 | 269 | 289 | 43 |
| GPU (chrome:gpu) | 4 | 32.5 | 31.3 | 29 | 359 | 379 | 42 |
| GPU (chrome:gpu) | 5 | 25.6 | 23.6 | 29 | 442 | 460 | 40 |

## Rodadas com a memória de vídeo a 95% ou mais do total da placa

- nenhuma

## Renderizadores vistos (WebGL, por célula)

- ng-cdp: ANGLE (Mesa, llvmpipe (LLVM 19.1.7 128 bits), OpenGL 4.5)
- ng-cdp-gpu: ANGLE (NVIDIA Corporation, <placa-de-video>/PCI/SSE2, OpenGL 4.5.0)

## Rodadas fora do ajuste

- 2026-10-23/motionmark/ng-cdp/quente-n2-r1 (True; 1/2)
- 2026-10-23/motionmark/ng-cdp/quente-n3-r4 (True; 2/3)
