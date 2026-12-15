# Controle 2 × 2 — gerado por analise/regerar.py

Carga todomvc, cache quente. Rodadas íntegras: 96 de 96. Rodada dirigida com sessão abaixo de 80% das ações possíveis fica fora do ajuste. ± = IC 95%.

## Custo por sessão e custo fixo por célula

| Célula | memória A: fixo (MiB) | memória A: por sessão (MiB) | PSS por sessão (MiB) | processador: fixo (núcleos) | processador: por sessão (núcleos) | pontos |
|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 40 ± 11 | 309 ± 4 | 295 ± 26 | -0.011 ± 0.010 | 0.165 ± 0.003 | 24 |
| Flotilha + imagem aerokube (Chrome 128) | 42 ± 12 | 256 ± 4 | 265 ± 23 | -0.001 ± 0.002 | 0.082 ± 0.001 | 24 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 23 ± 7 | 305 ± 2 | 288 ± 22 | -0.013 ± 0.011 | 0.160 ± 0.004 | 24 |
| Selenoid original + imagem aerokube (Chrome 128) | 24 ± 7 | 252 ± 2 | 256 ± 19 | -0.002 ± 0.002 | 0.077 ± 0.001 | 24 |

## Efeitos sobre o custo por sessão: memória A por sessão (MiB)

| Efeito | diferença |
|---|---|
| orquestrador (Flotilha − original), com a imagem aerokube (Chrome 128) | +4 ± 4 |
| orquestrador (Flotilha − original), com a imagem da Flotilha (Chrome 155) | +4 ± 4 |
| imagem (da Flotilha − aerokube), na Flotilha | +53 ± 5 |
| imagem (da Flotilha − aerokube), no Selenoid original | +53 ± 3 |
| interação (efeito da imagem na Flotilha − no original) | +0 ± 6 |

## Efeitos sobre o custo por sessão: processador por sessão (núcleos)

| Efeito | diferença |
|---|---|
| orquestrador (Flotilha − original), com a imagem aerokube (Chrome 128) | +0.005 ± 0.001 |
| orquestrador (Flotilha − original), com a imagem da Flotilha (Chrome 155) | +0.005 ± 0.005 |
| imagem (da Flotilha − aerokube), na Flotilha | +0.083 ± 0.003 |
| imagem (da Flotilha − aerokube), no Selenoid original | +0.084 ± 0.004 |
| interação (efeito da imagem na Flotilha − no original) | -0.000 ± 0.005 |

## Por parte da grade: custo por sessão (inclinação)

| Célula | navegador: MiB | orquestrador: MiB | podman.service: MiB | navegador: núcleos | orquestrador: núcleos | podman.service: núcleos |
|---|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 293.0 | -0.0 | 15.3 | 0.1600 | 0.0014 | 0.0038 |
| Flotilha + imagem aerokube (Chrome 128) | 239.6 | 0.0 | 15.9 | 0.0767 | 0.0013 | 0.0037 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 293.3 | -0.0 | 11.6 | 0.1588 | 0.0012 | 0.0004 |
| Selenoid original + imagem aerokube (Chrome 128) | 239.1 | -0.0 | 12.2 | 0.0751 | 0.0011 | 0.0004 |

## Por tipo de processo: custo por sessão (inclinação; processador em núcleos, PSS em MiB)

| Tipo | Família | Flotilha + imagem da Flotilha (Chrome 155): núcleos | Flotilha + imagem aerokube (Chrome 128): núcleos | Selenoid original + imagem da Flotilha (Chrome 155): núcleos | Selenoid original + imagem aerokube (Chrome 128): núcleos | Flotilha + imagem da Flotilha (Chrome 155): MiB | Flotilha + imagem aerokube (Chrome 128): MiB | Selenoid original + imagem da Flotilha (Chrome 155): MiB | Selenoid original + imagem aerokube (Chrome 128): MiB |
|---|---|---|---|---|---|---|---|---|---|
| chrome | navegador: processo principal | 0.0516 | 0.0200 | 0.0509 | 0.0195 | 67.1 | 61.9 | 67.3 | 61.7 |
| renderer | navegador: renderizador | 0.0384 | 0.0339 | 0.0377 | 0.0333 | 73.2 | 41.2 | 73.1 | 41.0 |
| utility | navegador: utilitários e zygote | 0.0302 | 0.0014 | 0.0315 | 0.0012 | 28.2 | 23.1 | 28.5 | 23.1 |
| chromedriver | tela, VNC e serviços da imagem | 0.0121 | 0.0132 | 0.0120 | 0.0131 | 4.6 | 3.5 | 4.6 | 3.5 |
| gpu-process | navegador: GPU | 0.0086 | 0.0069 | 0.0085 | 0.0067 | 21.2 | 27.2 | 21.0 | 27.3 |
| podman.service | orquestrador e podman | 0.0038 | 0.0037 | 0.0004 | 0.0004 | 16.0 | 16.8 | 7.1 | 7.7 |
| selenoid-grid.service | orquestrador e podman | 0.0014 | 0.0013 | 0.0000 | 0.0000 | -0.0 | -0.0 | 0.0 | 0.0 |
| selenoid-upstream.service | orquestrador e podman | 0.0000 | 0.0000 | 0.0012 | 0.0011 | 0.0 | 0.0 | -0.0 | -0.0 |
| Xvfb | tela, VNC e serviços da imagem | 0.0008 | 0.0007 | 0.0009 | 0.0007 | 45.7 | 46.9 | 45.6 | 46.9 |
| zygote | navegador: utilitários e zygote | 0.0006 | 0.0000 | 0.0006 | 0.0000 | 19.6 | 14.2 | 19.4 | 14.2 |
| fileserver | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 4.3 | 7.0 | 4.6 | 7.0 |
| fluxbox | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 3.0 | 3.2 | 3.0 | 3.2 |
| pulseaudio | tela, VNC e serviços da imagem | 0.0000 | -0.0000 | 0.0000 | 0.0000 | 0.0 | 2.7 | 0.0 | 2.7 |
| chrome_crashpad | navegador: utilitários e zygote | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.9 | 0.9 | 0.9 | 0.9 |
| devtools | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 4.7 | 8.0 | 4.5 | 8.0 |
| entrypoint.sh | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.5 | 0.5 | 0.5 | 0.5 |
| xseld | tela, VNC e serviços da imagem | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 5.9 | 6.9 | 6.2 | 6.9 |

## Cobertura do processador por processo (soma por processo ÷ cpu.stat dos contêineres; mediana e extremos, rodadas com n ≥ 1)

| Célula | cobertura |
|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 0.899 (0.883–0.931) |
| Flotilha + imagem aerokube (Chrome 128) | 0.995 (0.991–1.003) |
| Selenoid original + imagem da Flotilha (Chrome 155) | 0.904 (0.889–0.931) |
| Selenoid original + imagem aerokube (Chrome 128) | 0.995 (0.989–1.003) |

## Início por sessão e latência das ações

| Célula | sessões | criação: mediana (extremos) (s) | navegação: mediana (s) | latência p50 em n = 1 (s) | latência p50 em n = 5 (s) |
|---|---|---|---|---|---|
| Flotilha + imagem da Flotilha (Chrome 155) | 60 | 1.54 (1.41–2.10) | 0.22 | 0.091 | 0.113 |
| Flotilha + imagem aerokube (Chrome 128) | 60 | 3.32 (2.63–4.03) | 0.14 | 0.098 | 0.099 |
| Selenoid original + imagem da Flotilha (Chrome 155) | 60 | 1.53 (1.36–1.90) | 0.20 | 0.092 | 0.110 |
| Selenoid original + imagem aerokube (Chrome 128) | 60 | 3.22 (2.74–3.85) | 0.13 | 0.094 | 0.097 |

## Rodadas fora do ajuste

- nenhuma
