# Limite em 16 vCPU: rodada ng-dev × novembro

Gerado por `limite-escala/analise/comparar.py` (rodada ng-dev) a partir de `dados/derivados/` daqui e de `../../limite-escala/dados/derivados/`.

## Controle: `selenoid-ng-e68c68d` (critério: `n_ritmo` de 77 a 84)

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-e68c68d` | 2026-11-12 | 1 | 82 | 82 | 89 | abertura |

## Flotilha da dev × Flotilha de novembro, no padrão de cada um

Aqui:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng` | 2026-11-12 | 1 | 115 | 115 | 122 | abertura |
| `selenoid-ng` | 2026-11-12 | 2 | 114 | 114 | 124 | abertura |
| `selenoid-ng` | 2026-11-12 | 3 | 113 | 113 | 121 | abertura |
| `selenoid-ng` | 2026-11-17 | 4 | 115 | 115 | 120 | abertura |

Novembro:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng` | 2026-11-04 | 1 | 82 | 82 | 86 | abertura |
| `selenoid-ng` | 2026-11-07 | 2 | 79 | 79 | 84 | abertura |
| `selenoid-ng` | 2026-11-07 | 3 | 79 | 79 | 82 | abertura |

## Flotilha com VNC

Aqui:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-vnc` | 2026-11-17 | 3 | 119 | 119 | 131 | abertura |
| `selenoid-ng-vnc` | 2026-11-17 | 4 | 115 | 115 | 126 | abertura |

Novembro:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-vnc` | 2026-11-07 | 1 | 82 | 82 | 87 | abertura |
| `selenoid-ng-vnc` | 2026-11-07 | 2 | 79 | 79 | 84 | abertura |

## Flotilha com a imagem do original (Chrome 128)

Aqui:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-imagem-original` | 2026-11-17 | 3 | 126 | 126 | 147 |  |
| `selenoid-ng-imagem-original` | 2026-11-17 | 4 | 126 | 126 | 147 |  |
| `selenoid-ng-imagem-original` | 2026-11-25 | 5 | 132 | 132 | 154 |  |

Novembro:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-08 | 1 | 128 | 128 | 150 |  |
| `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-09 | 2 | 127 | 127 | 149 |  |

## Selenoid original (Chrome 128)

Aqui:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-original` | 2026-11-17 | 1 | 135 | 135 | 158 |  |
| `selenoid-original` | 2026-11-17 | 2 | 135 | 135 | 159 |  |

Novembro:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-original` | 2026-11-04 | 1 | 135 | 135 | 195 | abertura |
| `selenoid-original` | 2026-11-08 | 2 | 134 | 134 | 157 |  |

## Flotilha com a imagem do original, sem a rede por sessão

Aqui:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-imagem-original-sem-rede` | 2026-11-25 | 1 | 136 | 136 | 157 |  |

Novembro:

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|

## Fora das comparações: página da interface aberta

O coletor da Flotilha fica ligado enquanto alguém lê o `/status` (LOG da rodada, 17/nov 14h30).

| grade | data | subida | n_ritmo | abertas_no_ritmo | n_ok | causa |
|---|---|---|---|---|---|---|
| `selenoid-ng-imagem-original` | 2026-11-16 | 1 | 121 | 121 | 143 |  |
| `selenoid-ng-imagem-original` | 2026-11-16 | 2 | 120 | 120 | 141 |  |
| `selenoid-ng-vnc` | 2026-11-16 | 1 | 114 | 114 | 120 | abertura |
| `selenoid-ng-vnc` | 2026-11-16 | 2 | 110 | 110 | 115 | abertura |

## No degrau de 100 sessões

Processador da VM em vCPU; serviço do Podman e demais serviços da grade em núcleos; memória usada em GiB; p99 do atraso em s.

| fonte | grade | data | subida | VM | Podman | demais serviços | memória | atraso p99 |
|---|---|---|---|---|---|---|---|---|
| aqui | `selenoid-ng` | 2026-11-12 | 1 | 14.27 | 0.06 | 0.18 | 31.14 | 0.00 |
| aqui | `selenoid-ng` | 2026-11-12 | 2 | 14.08 | 0.06 | 0.18 | 31.16 | 0.00 |
| aqui | `selenoid-ng` | 2026-11-12 | 3 | 14.21 | 0.06 | 0.17 | 31.17 | 0.00 |
| aqui | `selenoid-ng` | 2026-11-17 | 4 | 13.95 | 0.10 | 0.18 | 31.13 | 0.00 |
| aqui | `selenoid-ng-vnc` | 2026-11-16 | 1 (interface aberta) | 13.89 | 0.60 | 0.21 | 33.21 | 0.00 |
| aqui | `selenoid-ng-vnc` | 2026-11-16 | 2 (interface aberta) | 14.43 | 0.60 | 0.22 | 33.27 | 0.00 |
| aqui | `selenoid-ng-vnc` | 2026-11-17 | 3 | 13.25 | 0.06 | 0.18 | 33.13 | 0.00 |
| aqui | `selenoid-ng-vnc` | 2026-11-17 | 4 | 13.82 | 0.06 | 0.17 | 33.12 | 0.00 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-16 | 1 (interface aberta) | 13.33 | 0.59 | 0.21 | 30.08 | 0.00 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-16 | 2 (interface aberta) | 13.39 | 0.60 | 0.22 | 30.07 | 0.00 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-17 | 3 | 12.90 | 0.06 | 0.17 | 29.97 | 0.00 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-17 | 4 | 13.14 | 0.07 | 0.17 | 30.02 | 0.00 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-25 | 5 | 12.46 | 0.07 | 0.17 | 29.93 | 0.00 |
| novembro | `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-08 | 1 | 12.50 | 0.60 | 0.21 | 29.95 | 0.00 |
| novembro | `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-09 | 2 | 12.77 | 0.56 | 0.21 | 29.99 | 0.00 |
| aqui | `selenoid-original` | 2026-11-17 | 1 | 12.21 | 0.09 | 0.19 | 29.81 | 0.00 |
| aqui | `selenoid-original` | 2026-11-17 | 2 | 12.00 | 0.06 | 0.18 | 29.84 | 0.00 |
| novembro | `selenoid-original` | 2026-11-04 | 1 | 12.11 | 0.09 | 0.19 | 28.18 | 0.00 |
| novembro | `selenoid-original` | 2026-11-08 | 2 | 12.22 | 0.08 | 0.19 | 29.82 | 0.00 |
| aqui | `selenoid-ng-imagem-original-sem-rede` | 2026-11-25 | 1 | 12.06 | 0.07 | 0.17 | 29.86 | 0.00 |

## Processador sem o Podman, degraus de 80 a 100 sessões

Processador da VM menos o do serviço do Podman, em vCPU, média dos degraus da faixa.

| fonte | grade | data | subida | degraus | VM − Podman |
|---|---|---|---|---|---|
| aqui | `selenoid-ng` | 2026-11-12 | 1 | 21 | 12.69 |
| aqui | `selenoid-ng` | 2026-11-12 | 2 | 21 | 12.66 |
| aqui | `selenoid-ng` | 2026-11-12 | 3 | 21 | 12.70 |
| aqui | `selenoid-ng` | 2026-11-17 | 4 | 21 | 12.37 |
| novembro | `selenoid-ng` | 2026-11-04 | 1 | 8 | 9.42 |
| novembro | `selenoid-ng` | 2026-11-07 | 2 | 8 | 9.39 |
| novembro | `selenoid-ng` | 2026-11-07 | 3 | 14 | 9.37 |
| aqui | `selenoid-ng-vnc` | 2026-11-16 | 1 (interface aberta) | 21 | 11.95 |
| aqui | `selenoid-ng-vnc` | 2026-11-16 | 2 (interface aberta) | 21 | 12.51 |
| aqui | `selenoid-ng-vnc` | 2026-11-17 | 3 | 21 | 11.89 |
| aqui | `selenoid-ng-vnc` | 2026-11-17 | 4 | 21 | 12.51 |
| novembro | `selenoid-ng-vnc` | 2026-11-07 | 1 | 11 | 9.50 |
| novembro | `selenoid-ng-vnc` | 2026-11-07 | 2 | 10 | 9.49 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-16 | 1 (interface aberta) | 21 | 11.58 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-16 | 2 (interface aberta) | 21 | 11.71 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-17 | 3 | 21 | 11.62 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-17 | 4 | 21 | 11.80 |
| aqui | `selenoid-ng-imagem-original` | 2026-11-25 | 5 | 21 | 11.12 |
| novembro | `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-08 | 1 | 21 | 10.89 |
| novembro | `selenoid-ng-16cpus-imagem-original-sem-coletor` | 2026-11-09 | 2 | 21 | 11.01 |
| aqui | `selenoid-original` | 2026-11-17 | 1 | 21 | 10.80 |
| aqui | `selenoid-original` | 2026-11-17 | 2 | 21 | 10.77 |
| novembro | `selenoid-original` | 2026-11-04 | 1 | 21 | 10.85 |
| novembro | `selenoid-original` | 2026-11-08 | 2 | 21 | 10.98 |
| aqui | `selenoid-ng-imagem-original-sem-rede` | 2026-11-25 | 1 | 21 | 10.81 |

## Conferência do processador

Degraus acima de 16,16 vCPU: 0.

**Resultado:** passa.
