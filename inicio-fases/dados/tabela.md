# Início por fase — gerado por analise/regerar.py

Rodadas íntegras: 120 de 120. Uma sessão por rodada; mediana (mín–máx) em segundos. No Grid, "cliente e rede" inclui o Router e a fila antes de o Distributor registrar o pedido.

## Fases por célula e cache

| Célula | Cache | sessões | criação (cliente) | distribuição | contêiner | serviço (driver pronto) | sessão no navegador | registro no Grid | cliente e rede | navegação |
|---|---|---|---|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | quente | 10 | 1.44 (1.36–1.68) | 0.00 (0.00–0.00) | 0.44 (0.35–0.66) | 0.09 (0.01–0.12) | 0.91 (0.87–1.00) | – | 0.00 (0.00–0.02) | 0.20 (0.18–0.22) |
| Flotilha + imagem da Flotilha (Chrome 155) | frio | 10 | 2.15 (2.05–2.29) | 0.00 (0.00–0.00) | 0.52 (0.43–0.72) | 0.36 (0.25–0.40) | 1.27 (1.25–1.43) | – | 0.00 (0.00–0.01) | 0.21 (0.19–0.25) |
| Flotilha + imagem do original (Chrome 128) | quente | 10 | 3.07 (2.80–3.64) | 0.00 (0.00–0.02) | 0.36 (0.34–0.49) | 1.95 (1.62–2.38) | 0.77 (0.74–0.81) | – | 0.00 (0.00–0.00) | 0.13 (0.12–0.15) |
| Flotilha + imagem do original (Chrome 128) | frio | 10 | 4.09 (3.69–4.59) | 0.00 (0.00–0.00) | 0.45 (0.41–0.54) | 2.27 (1.86–2.71) | 1.35 (1.32–1.41) | – | 0.00 (0.00–0.00) | 0.16 (0.14–0.17) |
| Selenoid original + imagem da Flotilha (Chrome 155) | quente | 10 | 1.44 (1.35–1.72) | 0.00 (0.00–0.00) | 0.44 (0.35–0.66) | 0.09 (0.04–0.12) | 0.90 (0.87–1.03) | – | 0.00 (0.00–0.01) | 0.19 (0.18–0.21) |
| Selenoid original + imagem da Flotilha (Chrome 155) | frio | 10 | 2.12 (2.03–2.42) | 0.00 (0.00–0.00) | 0.53 (0.41–0.78) | 0.36 (0.25–0.40) | 1.27 (1.24–1.39) | – | 0.00 (0.00–0.00) | 0.21 (0.18–0.24) |
| Selenoid original + imagem do original (Chrome 128) | quente | 10 | 3.27 (2.76–3.62) | 0.00 (0.00–0.00) | 0.42 (0.34–1.08) | 1.88 (1.58–2.44) | 0.77 (0.75–0.81) | – | 0.00 (0.00–0.00) | 0.14 (0.12–0.14) |
| Selenoid original + imagem do original (Chrome 128) | frio | 10 | 4.14 (3.60–4.45) | 0.00 (0.00–0.02) | 0.42 (0.39–0.60) | 2.35 (1.86–2.70) | 1.34 (1.31–1.38) | – | 0.00 (0.00–0.00) | 0.15 (0.14–0.16) |
| Grid 4 clássico | quente | 10 | 0.73 (0.70–0.76) | – | – | – | 0.70 (0.67–0.73) | 0.02 (0.01–0.02) | 0.01 (0.01–0.02) | 0.20 (0.19–0.22) |
| Grid 4 clássico | frio | 10 | 1.33 (1.27–1.38) | – | – | – | 1.29 (1.25–1.34) | 0.02 (0.01–0.02) | 0.02 (0.01–0.02) | 0.22 (0.20–0.25) |
| Grid 4 dinâmico | quente | 10 | 6.74 (6.62–6.95) | 0.01 (0.01–0.01) | 0.64 (0.54–0.84) | 4.29 (4.28–4.30) | 1.76 (1.72–1.82) | 0.02 (0.01–0.03) | 0.02 (0.01–0.02) | 0.25 (0.24–0.26) |
| Grid 4 dinâmico | frio | 10 | 8.17 (8.05–8.49) | 0.01 (0.01–0.01) | 0.66 (0.58–1.01) | 4.81 (4.80–4.82) | 2.64 (2.59–2.69) | 0.01 (0.01–0.02) | 0.02 (0.01–0.03) | 0.25 (0.23–0.26) |

## Análise de variância (resposta: log10 do tempo de criação visto pelo cliente)

### Ferramenta × cache (configurações da campanha 1)

Repetições por célula no cálculo: 10; níveis: Flotilha, Grid 4 clássico, Grid 4 dinâmico, Selenoid original; frio, quente

| Efeito | SS | gl | MS | F | p | fração da variação |
|---|---|---|---|---|---|---|
| ferramenta | 8.6629 | 3 | 2.88762 | 5161.8 | < 0,0001 | 93.5% |
| cache | 0.4712 | 1 | 0.47118 | 842.3 | < 0,0001 | 5.1% |
| ferramenta × cache | 0.0942 | 3 | 0.03142 | 56.2 | < 0,0001 | 1.0% |
| erro | 0.0403 | 72 | 0.00056 | – | – | 0.4% |

### Orquestrador × imagem × cache (células dos Selenoid)

Repetições por célula no cálculo: 10; níveis: selenoid-ng, selenoid-original; aerokube, images-ng; frio, quente

| Efeito | SS | gl | MS | F | p | fração da variação |
|---|---|---|---|---|---|---|
| orquestrador | 0.0003 | 1 | 0.00027 | 0.2 | 0.63 | 0.0% |
| imagem | 1.8458 | 1 | 1.84581 | 1626.1 | < 0,0001 | 78.9% |
| cache | 0.3917 | 1 | 0.39167 | 345.1 | < 0,0001 | 16.7% |
| orquestrador × imagem | 0.0000 | 1 | 0.00002 | 0.0 | 0.89 | 0.0% |
| orquestrador × cache | 0.0004 | 1 | 0.00043 | 0.4 | 0.54 | 0.0% |
| imagem × cache | 0.0184 | 1 | 0.01838 | 16.2 | 0.00014 | 0.8% |
| orquestrador × imagem × cache | 0.0003 | 1 | 0.00030 | 0.3 | 0.61 | 0.0% |
| erro | 0.0817 | 72 | 0.00114 | – | – | 3.5% |

## Rodadas com falha

- nenhuma

## Rodadas de chamada com o aquecimento falho (nas tabelas, marcadas no CSV)

- nenhuma
