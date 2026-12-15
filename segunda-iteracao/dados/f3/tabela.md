# F3 do T4: oito células na VM 750 (gerado por analise.py)

Carga todomvc, cache quente, rotina do 2 × 2 do TCC. Rodadas íntegras: 191 de 192. Inclinação da reta y = a + b·n (custo por sessão), ± = IC 95 %.

## Custo por sessão, por célula

| célula | memória A (MiB) | fixo, memória A (MiB) | shmem (MiB) | PSS (MiB) | processador (núcleos) | R² | pontos |
|---|---|---|---|---|---|---|---|
| aerokube, Chrome 128 | 248,4 ± 2,7 | 66,6 ± 8,2 | 41,3 ± 0,7 | 253,9 ± 18,0 | 0,0476 ± 0,0019 | 0,999 | 24 |
| NG atual, Chrome 128 | 206,8 ± 2,2 | 68,1 ± 6,6 | 34,2 ± 0,2 | 210,9 ± 15,9 | 0,0504 ± 0,0033 | 0,999 | 24 |
| aerokube, Chrome 155 | 268,8 ± 2,2 | 70,7 ± 6,5 | 24,8 ± 0,1 | 289,6 ± 20,3 | 0,0543 ± 0,0041 | 1,000 | 24 |
| NG atual, Chrome 155 | 245,7 ± 2,5 | 69,9 ± 7,6 | 23,2 ± 0,1 | 263,0 ± 18,7 | 0,0564 ± 0,0030 | 0,999 | 24 |
| imagem do TCC, Chrome 155 | 300,5 ± 2,6 | 68,8 ± 7,7 | 69,0 ± 0,1 | 283,1 ± 21,8 | 0,0919 ± 0,0043 | 1,000 | 24 |
| Chromium Debian 156 | 247,1 ± 3,1 | 64,9 ± 9,4 | 23,3 ± 0,4 | 267,4 ± 20,9 | 0,0599 ± 0,0024 | 0,999 | 24 |
| Chromium Debian 156, sem seccomp | 246,4 ± 2,8 | 66,2 ± 8,4 | 23,1 ± 0,1 | 266,6 ± 21,1 | 0,0619 ± 0,0039 | 0,999 | 24 |
| Chromium Alpine 156, sem seccomp | 251,4 ± 2,8 | 66,8 ± 8,2 | 23,5 ± 0,3 | 273,1 ± 22,9 | 0,0760 ± 0,0040 | 0,999 | 23 |

## Por parte da grade: custo por sessão (como no 2 × 2)

| célula | navegador: MiB | orquestrador: MiB | podman.service: MiB | navegador: núcleos | orquestrador: núcleos | podman.service: núcleos |
|---|---|---|---|---|---|---|
| aerokube, Chrome 128 | 239,3 ± 1,0 | 0,0 ± 0,2 | 8,7 ± 0,5 | 0,0467 ± 0,0018 | 0,0007 ± 0,0001 | 0,0002 ± 0,0000 |
| NG atual, Chrome 128 | 198,1 ± 0,8 | 0,0 ± 0,2 | 8,2 ± 0,5 | 0,0494 ± 0,0032 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |
| aerokube, Chrome 155 | 259,9 ± 0,5 | 0,1 ± 0,2 | 8,3 ± 0,6 | 0,0533 ± 0,0040 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |
| NG atual, Chrome 155 | 237,4 ± 1,2 | 0,0 ± 0,2 | 7,6 ± 0,6 | 0,0554 ± 0,0029 | 0,0008 ± 0,0001 | 0,0003 ± 0,0000 |
| imagem do TCC, Chrome 155 | 292,9 ± 0,8 | 0,1 ± 0,2 | 7,5 ± 0,5 | 0,0909 ± 0,0042 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |
| Chromium Debian 156 | 238,3 ± 1,5 | 0,1 ± 0,2 | 7,7 ± 0,4 | 0,0589 ± 0,0024 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |
| Chromium Debian 156, sem seccomp | 237,8 ± 1,2 | 0,1 ± 0,2 | 7,7 ± 0,5 | 0,0609 ± 0,0038 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |
| Chromium Alpine 156, sem seccomp | 243,3 ± 1,2 | 0,0 ± 0,2 | 7,6 ± 0,4 | 0,0750 ± 0,0040 | 0,0007 ± 0,0001 | 0,0003 ± 0,0000 |

## Comparações (diferença de inclinações)

| comparação | memória A (MiB) | shmem (MiB) | PSS (MiB) | processador, cpu.stat (núcleos) | processador, VM (núcleos) |
|---|---|---|---|---|---|
| fator imagem do TCC refeito na 750 (imagem do TCC 155 − aerokube 128) | 52,1 ± 3,6 | 27,7 ± 0,7 | 29,2 ± 27,5 | 0,0443 ± 0,0046 | 0,0620 ± 0,0064 |
| imagem do TCC − aerokube, os dois com o Chrome 155 | 31,7 ± 3,2 | 44,2 ± 0,1 | −6,5 ± 28,9 | 0,0376 ± 0,0058 | 0,0525 ± 0,0075 |
| imagem atual do NG − imagem do TCC, Chrome 155 (o T4 e o resto do images-ng desde o 26248ea) | −54,8 ± 3,5 | −45,8 ± 0,2 | −20,1 ± 27,9 | −0,0355 ± 0,0051 | −0,0500 ± 0,0069 |
| NG atual com o Chrome 155 − aerokube com o 128 | −2,7 ± 3,6 | −18,1 ± 0,7 | 9,1 ± 25,3 | 0,0088 ± 0,0034 | 0,0120 ± 0,0053 |
| imagem, Chrome 128 (NG atual − aerokube) | −41,6 ± 3,4 | −7,1 ± 0,7 | −43,0 ± 23,3 | 0,0028 ± 0,0037 | 0,0042 ± 0,0051 |
| imagem, Chrome 155 (NG atual − aerokube) | −23,1 ± 3,2 | −1,6 ± 0,1 | −26,7 ± 26,8 | 0,0022 ± 0,0049 | 0,0026 ± 0,0066 |
| versão 155 − 128, imagem aerokube | 20,4 ± 3,4 | −16,5 ± 0,7 | 35,7 ± 26,4 | 0,0066 ± 0,0044 | 0,0094 ± 0,0061 |
| versão 155 − 128, imagem NG atual | 39,0 ± 3,2 | −11,0 ± 0,2 | 52,1 ± 23,9 | 0,0060 ± 0,0043 | 0,0077 ± 0,0057 |
| Chromium Debian 156 − Google Chrome 155 na imagem do NG (navegador, versão, imagem e flags mudam juntos) | 1,4 ± 3,9 | 0,1 ± 0,4 | 4,5 ± 27,3 | 0,0034 ± 0,0038 | 0,0030 ± 0,0049 |
| flag sem seccomp, Chromium Debian (com − sem a flag) | −0,7 ± 4,1 | −0,2 ± 0,4 | −0,8 ± 28,8 | 0,0020 ± 0,0044 | 0,0023 ± 0,0052 |
| F3: Alpine − Debian (Chromium 156, os dois sem seccomp) | 5,0 ± 3,8 | 0,4 ± 0,3 | 6,6 ± 30,2 | 0,0141 ± 0,0054 | 0,0144 ± 0,0070 |
| interação imagem × versão ((NG − aerokube) no 155 − no 128) | 18,5 ± 4,6 | 5,5 ± 0,7 | 16,3 ± 35,1 | −0,0006 ± 0,0061 | −0,0017 ± 0,0083 |

## PSS por sessão, por tipo de processo do contêiner do navegador (MiB; só a inclinação, sem IC)

| célula | renderer | chrome | chromium | gpu-process | utility | zygote | Xvfb | chromedriver |
|---|---|---|---|---|---|---|---|---|
| aerokube, Chrome 128 | 40,6 | 60,8 | 0,0 | 27,3 | 23,1 | 14,2 | 46,0 | 3,5 |
| NG atual, Chrome 128 | 39,6 | 45,8 | 0,0 | 23,0 | 22,5 | 16,6 | 32,1 | 3,4 |
| aerokube, Chrome 155 | 73,9 | 58,0 | 0,0 | 19,8 | 28,2 | 17,0 | 48,7 | 4,7 |
| NG atual, Chrome 155 | 72,5 | 56,9 | 0,0 | 21,2 | 27,6 | 19,4 | 32,2 | 4,5 |
| imagem do TCC, Chrome 155 | 72,8 | 66,3 | 0,0 | 21,0 | 27,9 | 19,5 | 45,5 | 4,5 |
| Chromium Debian 156 | 79,6 | 0,0 | 59,1 | 20,4 | 26,2 | 16,5 | 32,0 | 4,8 |
| Chromium Debian 156, sem seccomp | 79,0 | 0,0 | 59,2 | 20,3 | 26,0 | 16,5 | 32,0 | 4,8 |
| Chromium Alpine 156, sem seccomp | 76,1 | 0,0 | 60,2 | 19,5 | 30,3 | 18,5 | 33,2 | 8,2 |

## Processador por sessão, por tipo de processo do contêiner do navegador (núcleos; só a inclinação, sem IC)

| célula | renderer | chrome | chromium | gpu-process | utility | zygote | Xvfb | chromedriver |
|---|---|---|---|---|---|---|---|---|
| aerokube, Chrome 128 | 0,0215 | 0,0110 | 0,0000 | 0,0046 | 0,0010 | 0,0001 | 0,0005 | 0,0077 |
| NG atual, Chrome 128 | 0,0229 | 0,0120 | 0,0000 | 0,0049 | 0,0009 | 0,0001 | 0,0006 | 0,0079 |
| aerokube, Chrome 155 | 0,0244 | 0,0141 | 0,0000 | 0,0057 | 0,0010 | 0,0001 | 0,0006 | 0,0069 |
| NG atual, Chrome 155 | 0,0254 | 0,0146 | 0,0000 | 0,0059 | 0,0009 | 0,0001 | 0,0007 | 0,0072 |
| imagem do TCC, Chrome 155 | 0,0253 | 0,0278 | 0,0000 | 0,0058 | 0,0130 | 0,0004 | 0,0007 | 0,0072 |
| Chromium Debian 156 | 0,0284 | 0,0000 | 0,0150 | 0,0064 | 0,0007 | 0,0001 | 0,0006 | 0,0071 |
| Chromium Debian 156, sem seccomp | 0,0287 | 0,0000 | 0,0158 | 0,0064 | 0,0007 | 0,0001 | 0,0006 | 0,0075 |
| Chromium Alpine 156, sem seccomp | 0,0379 | 0,0000 | 0,0167 | 0,0103 | 0,0008 | 0,0001 | 0,0007 | 0,0071 |

## Sanidade

| célula | idade máxima no fim da janela (s) | criação da sessão, mediana (s) | ações: mediana (s) | memória disponível da VM, menor mínimo das rodadas (MiB) |
|---|---|---|---|---|
| aerokube, Chrome 128 | 72,1 | 2,71 | 0,056 | 1921 |
| NG atual, Chrome 128 | 66,4 | 1,14 | 0,058 | 2120 |
| aerokube, Chrome 155 | 72,2 | 2,80 | 0,058 | 1839 |
| NG atual, Chrome 155 | 68,1 | 1,24 | 0,060 | 1933 |
| imagem do TCC, Chrome 155 | 66,0 | 1,23 | 0,064 | 1626 |
| Chromium Debian 156 | 74,0 | 1,23 | 0,059 | 1915 |
| Chromium Debian 156, sem seccomp | 69,3 | 1,29 | 0,065 | 1919 |
| Chromium Alpine 156, sem seccomp | 72,7 | 1,55 | 0,066 | 1907 |

Imagem de cada rodada (com carga e a frio) no journal da t4-f3: 490 criações de contêiner dentro das rodadas; todas da imagem da célula e em número igual a n.

Swap da VM (pswpout): 1299 páginas antes da série, 17948 depois das medições finais: 65 MiB levados ao swap no total.

## Início com o cache de páginas da VM descartado (n = 1 por rodada; rodadas que falharam ficam fora)

| célula | rodadas | criação da sessão, mediana (mín.–máx., s) |
|---|---|---|
| Chromium Debian 156, sem seccomp | 5 | 1,95 (1,60–7,02) |
| Chromium Alpine 156, sem seccomp | 5 | 2,08 (2,08–4,17) |

## Rodadas fora do ajuste

- 2026-11-03/todomvc/alpine156s/quente-n5-r2: falhou

## O que o 2 × 2 do TCC mediu na VM 810 (`<experimento>/compat-2x2/dados/derivados/tabela.md:9-10 e 38-39`)

| célula daqui | no 2 × 2 | 2 × 2: memória A (MiB) | 2 × 2: navegador (MiB) | 2 × 2: processador (núcleos) | aqui: memória A (MiB) | aqui: navegador (MiB) | aqui: processador (núcleos) |
|---|---|---|---|---|---|---|---|
| imagem do TCC, Chrome 155 | NG + imagem do NG (Chrome 155) | 309 ± 4 | 293,0 | 0,165 ± 0,003 | 300,5 ± 2,6 | 292,9 ± 0,8 | 0,0919 ± 0,0043 |
| aerokube, Chrome 128 | NG + imagem aerokube (Chrome 128) | 256 ± 4 | 239,6 | 0,082 ± 0,001 | 248,4 ± 2,7 | 239,3 ± 1,0 | 0,0476 ± 0,0019 |
