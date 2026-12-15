# Controle 2 × 2 — gerado por analise/regerar.py

Carga todomvc, cache quente. Rodadas íntegras: 96 de 96. Rodada dirigida com sessão abaixo de 80% das ações possíveis fica fora do ajuste. ± = IC 95%.

## Custo por sessão e custo fixo por célula

| Célula | memória A: fixo (MiB) | memória A: por sessão (MiB) | PSS por sessão (MiB) | processador: fixo (núcleos) | processador: por sessão (núcleos) | pontos |
|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 38 ± 11 | 250 ± 4 | 267 ± 21 | -0.012 ± 0.010 | 0.103 ± 0.003 | 24 |
| Flotilha + imagem do original (Chrome 128) | 40 ± 11 | 253 ± 3 | 257 ± 21 | -0.008 ± 0.005 | 0.095 ± 0.002 | 24 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 38 ± 7 | 250 ± 2 | 266 ± 19 | -0.012 ± 0.009 | 0.101 ± 0.003 | 24 |
| Selenoid original + imagem do original (Chrome 128) | 38 ± 6 | 253 ± 2 | 257 ± 19 | -0.008 ± 0.005 | 0.094 ± 0.002 | 24 |

## Efeitos sobre o custo por sessão: memória A por sessão (MiB)

| Efeito | diferença |
|---|---|
| orquestrador (Flotilha − original), com a imagem do original (Chrome 128) | +1 ± 4 |
| orquestrador (Flotilha − original), com a imagem da Flotilha (Chrome 155) | +0 ± 4 |
| imagem (da Flotilha − aerokube), na Flotilha | -3 ± 5 |
| imagem (da Flotilha − aerokube), no Selenoid original | -3 ± 3 |
| interação (efeito da imagem na Flotilha − no original) | -0 ± 6 |

## Efeitos sobre o custo por sessão: processador por sessão (núcleos)

| Efeito | diferença |
|---|---|
| orquestrador (Flotilha − original), com a imagem do original (Chrome 128) | +0.001 ± 0.002 |
| orquestrador (Flotilha − original), com a imagem da Flotilha (Chrome 155) | +0.002 ± 0.004 |
| imagem (da Flotilha − aerokube), na Flotilha | +0.008 ± 0.003 |
| imagem (da Flotilha − aerokube), no Selenoid original | +0.007 ± 0.003 |
| interação (efeito da imagem na Flotilha − no original) | +0.000 ± 0.005 |

## Por parte da grade: custo por sessão (inclinação)

| Célula | navegador: MiB | orquestrador: MiB | podman.service: MiB | navegador: núcleos | orquestrador: núcleos | podman.service: núcleos |
|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 236.4 | -0.0 | 12.0 | 0.1008 | 0.0012 | 0.0007 |
| Flotilha + imagem do original (Chrome 128) | 239.9 | 0.0 | 12.8 | 0.0933 | 0.0012 | 0.0006 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 236.1 | 0.0 | 11.7 | 0.0994 | 0.0011 | 0.0004 |
| Selenoid original + imagem do original (Chrome 128) | 239.3 | -0.0 | 12.8 | 0.0921 | 0.0011 | 0.0004 |

## Por tipo de processo: custo por sessão (inclinação; processador em núcleos, PSS em MiB)

| Tipo | Família | Flotilha + imagem da Flotilha (Chrome 155): núcleos | Flotilha + imagem do original (Chrome 128): núcleos | Selenoid original + imagem da Flotilha (Chrome 155): núcleos | Selenoid original + imagem do original (Chrome 128): núcleos | Flotilha + imagem da Flotilha (Chrome 155): MiB | Flotilha + imagem do original (Chrome 128): MiB | Selenoid original + imagem da Flotilha (Chrome 155): MiB | Selenoid original + imagem do original (Chrome 128): MiB |
|---|---|---|---|---|---|---|---|---|---|
| renderer | navegador: renderizador | 0.0388 | 0.0347 | 0.0376 | 0.0343 | 72.8 | 41.3 | 72.3 | 41.4 |
| chrome | navegador: processo principal | 0.0335 | 0.0301 | 0.0338 | 0.0298 | 57.0 | 61.7 | 57.0 | 61.7 |
| chromedriver | tela, VNC e serviços da imagem | 0.0125 | 0.0136 | 0.0122 | 0.0134 | 4.6 | 3.5 | 4.6 | 3.5 |
| gpu-process | navegador: GPU | 0.0087 | 0.0071 | 0.0084 | 0.0070 | 21.4 | 27.6 | 21.2 | 27.1 |
| utility | navegador: utilitários e zygote | 0.0050 | 0.0059 | 0.0051 | 0.0057 | 27.9 | 23.1 | 27.9 | 23.1 |
| selenoid-grid.service | orquestrador e podman | 0.0012 | 0.0012 | 0.0000 | 0.0000 | -0.0 | 0.0 | 0.0 | 0.0 |
| selenoid-upstream.service | orquestrador e podman | 0.0000 | 0.0000 | 0.0011 | 0.0011 | 0.0 | 0.0 | -0.0 | -0.0 |
| Xvfb | tela, VNC e serviços da imagem | 0.0009 | 0.0007 | 0.0008 | 0.0007 | 32.0 | 47.0 | 32.0 | 46.9 |
| podman.service | orquestrador e podman | 0.0007 | 0.0006 | 0.0004 | 0.0004 | 7.9 | 8.4 | 7.3 | 7.8 |
| zygote | navegador: utilitários e zygote | 0.0000 | 0.0001 | 0.0001 | 0.0001 | 19.5 | 14.2 | 19.4 | 14.2 |
| xseld | tela, VNC e serviços da imagem | 0.0000 | -0.0000 | 0.0000 | 0.0000 | 6.3 | 6.9 | 6.4 | 6.9 |
| devtools | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 4.4 | 8.0 | 4.5 | 8.0 |
| pulseaudio | tela, VNC e serviços da imagem | 0.0000 | -0.0000 | 0.0000 | 0.0000 | 0.0 | 2.7 | 0.0 | 2.7 |
| chrome_crashpad | navegador: utilitários e zygote | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.9 | 0.9 | 0.9 | 0.9 |
| entrypoint.sh | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.6 | 0.5 | 0.6 | 0.5 |
| fileserver | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 4.1 | 7.0 | 4.1 | 7.0 |
| fluxbox | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 3.1 | 3.2 | 3.1 | 3.2 |

## Cobertura do processador por processo (soma por processo ÷ cpu.stat dos contêineres; mediana e extremos, rodadas com n ≥ 1)

| Célula | cobertura |
|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 0.990 (0.985–1.002) |
| Flotilha + imagem do original (Chrome 128) | 0.991 (0.989–1.004) |
| Selenoid original + imagem da Flotilha (Chrome 155) | 0.989 (0.984–1.003) |
| Selenoid original + imagem do original (Chrome 128) | 0.991 (0.987–1.005) |

## Início por sessão e latência das ações

| Célula | sessões | criação: mediana (extremos) (s) | navegação: mediana (s) | latência p50 em n = 1 (s) | latência p50 em n = 5 (s) |
|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 60 | 1.49 (1.32–2.27) | 0.20 | 0.092 | 0.096 |
| Flotilha + imagem do original (Chrome 128) | 60 | 3.46 (2.88–3.90) | 0.14 | 0.100 | 0.102 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 60 | 1.42 (1.28–2.00) | 0.20 | 0.091 | 0.093 |
| Selenoid original + imagem do original (Chrome 128) | 60 | 3.28 (2.61–3.76) | 0.14 | 0.099 | 0.101 |

## Rodadas fora do ajuste

- nenhuma
