# Início por fase — gerado por analise/regerar.py

Rodadas íntegras: 80 de 80. Uma sessão por rodada; mediana (mín–máx) em segundos. No Grid, "cliente e rede" inclui o Router e a fila antes de o Distributor registrar o pedido.

## Fases por célula e cache

| Célula | Cache | sessões | criação (cliente) | distribuição | contêiner | serviço (driver pronto) | sessão no navegador | registro no Grid | cliente e rede | navegação |
|---|---|---|---|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | quente | 10 | 1.52 (1.41–1.84) | 0.00 (0.00–0.00) | 0.45 (0.34–0.76) | 0.09 (0.02–0.13) | 0.96 (0.92–1.03) | – | 0.00 (0.00–0.01) | 0.20 (0.19–0.21) |
| Flotilha + imagem da Flotilha (Chrome 155) | frio | 10 | 2.05 (1.97–2.15) | 0.00 (0.00–0.00) | 0.53 (0.43–0.64) | 0.22 (0.18–0.23) | 1.32 (1.27–1.40) | – | 0.00 (0.00–0.01) | 0.22 (0.20–0.26) |
| Flotilha + imagem aerokube (Chrome 128) | quente | 10 | 3.46 (3.11–3.85) | 0.00 (0.00–0.00) | 0.40 (0.35–0.52) | 2.25 (1.80–2.58) | 0.80 (0.77–0.84) | – | 0.00 (0.00–0.00) | 0.14 (0.12–0.15) |
| Flotilha + imagem aerokube (Chrome 128) | frio | 10 | 4.37 (3.88–4.50) | 0.00 (0.00–0.00) | 0.51 (0.42–0.60) | 2.44 (1.82–2.61) | 1.45 (1.41–1.48) | – | 0.00 (0.00–0.00) | 0.15 (0.15–0.16) |
| Selenoid original + imagem da Flotilha (Chrome 155) | quente | 10 | 1.59 (1.37–1.95) | 0.00 (0.00–0.00) | 0.52 (0.35–0.83) | 0.09 (0.04–0.12) | 0.92 (0.89–1.05) | – | 0.00 (0.00–0.00) | 0.19 (0.17–0.22) |
| Selenoid original + imagem da Flotilha (Chrome 155) | frio | 10 | 2.10 (1.95–2.45) | 0.00 (0.00–0.00) | 0.61 (0.41–1.02) | 0.20 (0.01–0.20) | 1.32 (1.25–1.42) | – | 0.00 (0.00–0.00) | 0.21 (0.19–0.22) |
| Selenoid original + imagem aerokube (Chrome 128) | quente | 10 | 3.37 (2.95–3.78) | 0.00 (0.00–0.00) | 0.45 (0.34–0.56) | 2.10 (1.71–2.57) | 0.79 (0.78–0.80) | – | 0.00 (0.00–0.00) | 0.14 (0.12–0.15) |
| Selenoid original + imagem aerokube (Chrome 128) | frio | 10 | 4.46 (3.89–4.73) | 0.00 (0.00–0.00) | 0.56 (0.42–1.28) | 2.47 (1.44–2.86) | 1.37 (1.35–1.42) | – | 0.00 (0.00–0.09) | 0.15 (0.14–0.16) |

## Análise de variância (resposta: log10 do tempo de criação visto pelo cliente)

### Ferramenta × cache (configurações da campanha 1)

Repetições por célula no cálculo: 10; níveis: Flotilha, Selenoid original; frio, quente

| Efeito | SS | gl | MS | F | p | fração da variação |
|---|---|---|---|---|---|---|
| ferramenta | 1.1052 | 1 | 1.10521 | 1185.6 | < 0,0001 | 86.2% |
| cache | 0.1421 | 1 | 0.14213 | 152.5 | < 0,0001 | 11.1% |
| ferramenta × cache | 0.0008 | 1 | 0.00080 | 0.9 | 0.36 | 0.1% |
| erro | 0.0336 | 36 | 0.00093 | – | – | 2.6% |

### Orquestrador × imagem × cache (células dos Selenoid)

Repetições por célula no cálculo: 10; níveis: selenoid-ng, selenoid-original; aerokube, images-ng; frio, quente

| Efeito | SS | gl | MS | F | p | fração da variação |
|---|---|---|---|---|---|---|
| orquestrador | 0.0003 | 1 | 0.00032 | 0.3 | 0.58 | 0.0% |
| imagem | 2.1572 | 1 | 2.15721 | 2053.8 | < 0,0001 | 86.0% |
| cache | 0.2734 | 1 | 0.27337 | 260.3 | < 0,0001 | 10.9% |
| orquestrador × imagem | 0.0004 | 1 | 0.00041 | 0.4 | 0.53 | 0.0% |
| orquestrador × cache | 0.0001 | 1 | 0.00012 | 0.1 | 0.73 | 0.0% |
| imagem × cache | 0.0026 | 1 | 0.00260 | 2.5 | 0.12 | 0.1% |
| orquestrador × imagem × cache | 0.0001 | 1 | 0.00011 | 0.1 | 0.75 | 0.0% |
| erro | 0.0756 | 72 | 0.00105 | – | – | 3.0% |

## Rodadas com falha

- nenhuma

## Rodadas de chamada com o aquecimento falho (nas tabelas, marcadas no CSV)

- nenhuma
