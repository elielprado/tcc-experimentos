# Campanha 1 — gerado por analise/regerar.py

Repetições no ajuste e nas figuras: todas (DESCARTAR_PRIMEIRA_REPETICAO = False). Série com autenticação Basic: só nos CSVs e na tabela própria. Rodada dirigida com sessão abaixo de 80% das ações possíveis: fora do ajuste (carga não sustentada).

## Carga motionmark

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | 633 ± 17 | 259 ± 6 | 0.997 | 30 |
| selenium-grid-4-classic 4.51.0 | pss | 827 ± 78 | 289 ± 26 | 0.950 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 1015 ± 19 | 263 ± 6 | 0.996 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | 481 ± 19 | 539 ± 6 | 0.999 | 30 |
| selenium-grid-4-dynamic 4.51.0 | pss | 692 ± 103 | 553 ± 34 | 0.975 | 30 |
| selenium-grid-4-dynamic 4.51.0 | vm | 855 ± 19 | 538 ± 6 | 0.999 | 30 |
| selenoid-ng | cgroup | 82 ± 32 | 316 ± 11 | 0.993 | 28 |
| selenoid-ng | pss | 189 ± 72 | 344 ± 24 | 0.971 | 28 |
| selenoid-ng | vm | 601 ± 32 | 317 ± 11 | 0.993 | 28 |
| selenoid-original | cgroup | 38 ± 7 | 280 ± 2 | 1.000 | 30 |
| selenoid-original | pss | 159 ± 48 | 286 ± 16 | 0.980 | 30 |
| selenoid-original | vm | 384 ± 8 | 285 ± 3 | 0.999 | 30 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | 0.048 ± 0.024 | 0.487 ± 0.008 | 0.998 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 0.099 ± 0.037 | 0.519 ± 0.012 | 0.996 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | -0.019 ± 0.021 | 0.576 ± 0.007 | 0.999 | 30 |
| selenium-grid-4-dynamic 4.51.0 | vm | 0.001 ± 0.036 | 0.626 ± 0.012 | 0.998 | 30 |
| selenoid-ng | cgroup | 0.015 ± 0.014 | 0.522 ± 0.005 | 1.000 | 28 |
| selenoid-ng | vm | 0.051 ± 0.022 | 0.550 ± 0.007 | 0.999 | 28 |
| selenoid-original | cgroup | -0.030 ± 0.016 | 0.463 ± 0.005 | 0.999 | 30 |
| selenoid-original | vm | -0.013 ± 0.016 | 0.477 ± 0.005 | 0.999 | 30 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | memoria | cgroup | 6 | 30 | 150.76 | 4, 24 | < 0.001 * | 24.3 | 5.4 | -29 | +8 | -2 (5) | 3.57 | 0.001 |
| selenium-grid-4-classic 4.51.0 | memoria | pss | 6 | 30 | 1197.86 | 4, 24 | < 0.001 * | 112.7 | 8.9 | -184 | +114 | -64 (5) | 2.25 | 0.032 |
| selenium-grid-4-classic 4.51.0 | memoria | vm | 6 | 30 | 48.36 | 4, 24 | < 0.001 * | 26.8 | 10.6 | -34 | +8 | -7 (5) | 4.39 | < 0.001 |
| selenium-grid-4-classic 4.51.0 | processador | cgroup | 6 | 30 | 62.45 | 4, 24 | < 0.001 * | 0.034 | 0.012 | -0.040 | -0.003 | -0.020 (5) | 1.69 | 0.101 |
| selenium-grid-4-classic 4.51.0 | processador | vm | 6 | 30 | 64.57 | 4, 24 | < 0.001 * | 0.051 | 0.018 | -0.062 | +0.007 | -0.015 (5) | 1.91 | 0.067 |
| selenium-grid-4-dynamic 4.51.0 | memoria | cgroup | 6 | 30 | 6.93 | 4, 24 | < 0.001 * | 19.9 | 20.7 | -24 | +4 | -13 (5) | 0.66 | 0.511 |
| selenium-grid-4-dynamic 4.51.0 | memoria | pss | 6 | 30 | 250.04 | 4, 24 | < 0.001 * | 148.0 | 25.6 | -231 | +119 | -172 (5) | 0.90 | 0.376 |
| selenium-grid-4-dynamic 4.51.0 | memoria | vm | 6 | 30 | 6.02 | 4, 24 | 0.002 * | 19.6 | 21.9 | -22 | -3 | -18 (5) | 0.61 | 0.547 |
| selenium-grid-4-dynamic 4.51.0 | processador | cgroup | 6 | 30 | 8.23 | 4, 24 | < 0.001 * | 0.023 | 0.022 | +0.024 | -0.010 | +0.030 (5) | -1.92 | 0.065 |
| selenium-grid-4-dynamic 4.51.0 | processador | vm | 6 | 30 | 6.42 | 4, 24 | 0.001 * | 0.038 | 0.041 | +0.026 | -0.001 | +0.055 (5) | -2.11 | 0.044 |
| selenoid-ng | memoria | cgroup | 6 | 28 | 514.44 | 4, 22 | < 0.001 * | 46.6 | 5.4 | -65 | +26 | -24 (5) | 3.56 | 0.001 |
| selenoid-ng | memoria | pss | 6 | 28 | 2067.90 | 4, 22 | < 0.001 * | 103.2 | 6.0 | -168 | +126 | -69 (5) | 1.76 | 0.090 |
| selenoid-ng | memoria | vm | 6 | 28 | 202.71 | 4, 22 | < 0.001 * | 45.1 | 8.4 | -62 | +22 | -25 (5) | 4.21 | < 0.001 |
| selenoid-ng | processador | cgroup | 6 | 28 | 14.05 | 4, 22 | < 0.001 * | 0.017 | 0.012 | -0.015 | -0.005 | -0.006 (5) | 1.10 | 0.280 |
| selenoid-ng | processador | vm | 6 | 28 | 18.54 | 4, 22 | < 0.001 * | 0.028 | 0.017 | -0.026 | -0.000 | -0.002 (5) | 1.52 | 0.141 |
| selenoid-original | memoria | cgroup | 6 | 30 | 3.60 | 4, 24 | 0.019 * | 6.0 | 8.7 | -9 | +8 | -1 (5) | -1.10 | 0.283 |
| selenoid-original | memoria | pss | 6 | 30 | 546.78 | 4, 24 | < 0.001 * | 69.7 | 8.2 | -118 | +90 | -47 (5) | 2.03 | 0.052 |
| selenoid-original | memoria | vm | 6 | 30 | 2.05 | 4, 24 | 0.119 | 5.9 | 11.2 | +1 | -1 | -2 (5) | -1.91 | 0.066 |
| selenoid-original | processador | cgroup | 6 | 30 | 118.89 | 4, 24 | < 0.001 * | 0.023 | 0.006 | +0.031 | -0.007 | +0.034 (5) | -0.27 | 0.786 |
| selenoid-original | processador | vm | 6 | 30 | 68.24 | 4, 24 | < 0.001 * | 0.023 | 0.008 | +0.031 | -0.009 | +0.032 (5) | -0.13 | 0.899 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | frio | 3 | 1.52 (1.33–1.60) | 0.25 (0.24–0.29) | 0.19 (0.03–0.21) | 0.02 (0.02–0.18) |
| selenium-grid-4-classic 4.51.0 | quente | 75 | 0.81 (0.73–1.23) | 0.30 (0.22–0.62) | 0.21 (0.03–0.37) | 0.03 (0.01–0.19) |
| selenium-grid-4-dynamic 4.51.0 | frio | 3 | 8.54 (8.16–8.55) | 0.28 (0.26–0.31) | 0.21 (0.03–0.22) | 0.03 (0.02–0.17) |
| selenium-grid-4-dynamic 4.51.0 | quente | 75 | 7.57 (6.60–22.02) | 0.33 (0.26–0.94) | 0.20 (0.04–0.40) | 0.04 (0.02–0.23) |
| selenoid-ng | frio | 3 | 2.29 (2.25–2.38) | 0.27 (0.24–0.28) | 0.20 (0.20–0.22) | 0.01 (0.01–0.02) |
| selenoid-ng | quente | 68 | 1.77 (1.55–2.79) | 0.27 (0.21–0.61) | 0.22 (0.03–0.47) | 0.03 (0.01–0.45) |
| selenoid-original | frio | 3 | 3.99 (3.73–4.11) | 0.18 (0.18–0.18) | 0.03 (0.02–0.03) | 0.19 (0.19–0.20) |
| selenoid-original | quente | 75 | 3.39 (2.76–3.99) | 0.20 (0.15–0.37) | 0.04 (0.01–0.38) | 0.19 (0.01–0.25) |

### Estado do benchmark ao fim da janela

| Grade | Cache | rodadas | sessões que terminaram antes do fim | estados vistos |
|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | frio | 3 | 0 | test-container |
| selenium-grid-4-classic 4.51.0 | quente | 30 | 0 | test-container |
| selenium-grid-4-dynamic 4.51.0 | frio | 3 | 0 | test-container |
| selenium-grid-4-dynamic 4.51.0 | quente | 30 | 0 | test-container |
| selenoid-ng | frio | 3 | 0 | test-container |
| selenoid-ng | quente | 28 | 0 | test-container |
| selenoid-original | frio | 3 | 0 | test-container |
| selenoid-original | quente | 30 | 0 | test-container |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng | selenium-grid-4-dynamic 4.51.0 | selenoid-original | selenium-grid-4-classic 4.51.0 |
|---|---|---|---|---|---|
| selenium-node-chrome.service | nó Java do Grid (no clássico inclui o navegador) | – | – | – | 962 |
| selenium-hub.service | orquestrador e podman | – | 230 | – | 262 |
| selenium-node-docker.service | orquestrador e podman | – | 210 | – | – |
| renderer | navegador: renderizador | 184 | 189 | 105 | – |
| java | nó Java do Grid (no clássico inclui o navegador) | – | 166 | – | – |
| chrome | navegador: processo principal | 127 | 130 | 133 | – |
| utility | navegador: utilitários e zygote | 53 | 112 | 45 | – |
| gpu-process | navegador: GPU | 32 | 104 | 43 | – |
| Xvfb | tela, VNC e serviços da imagem | 78 | 39 | 67 | – |
| podman.service | orquestrador e podman | 68 | – | 8 | – |
| python3 | tela, VNC e serviços da imagem | – | 65 | – | – |
| zygote | navegador: utilitários e zygote | 40 | 34 | 30 | – |
| selenoid-ui-upstream.service | orquestrador e podman | – | – | 25 | – |
| supervisord | tela, VNC e serviços da imagem | – | 18 | – | – |
| selenoid-upstream.service | orquestrador e podman | – | – | 16 | – |
| selenoid-grid.service | orquestrador e podman | 16 | – | – | – |
| chromedriver | tela, VNC e serviços da imagem | 14 | 14 | 12 | – |
| x11vnc | tela, VNC e serviços da imagem | – | 13 | – | – |
| xseld | tela, VNC e serviços da imagem | 11 | – | 7 | – |
| devtools | tela, VNC e serviços da imagem | 9 | – | 8 | – |
| fileserver | tela, VNC e serviços da imagem | 9 | – | 7 | – |
| fluxbox | tela, VNC e serviços da imagem | 7 | 9 | 7 | – |
| pulseaudio | tela, VNC e serviços da imagem | – | 6 | 7 | – |
| selenoid-ui.service | orquestrador e podman | 5 | – | – | – |
| bash | tela, VNC e serviços da imagem | – | 4 | – | – |
| chrome_crashpad | navegador: utilitários e zygote | 2 | 2 | 2 | – |
| entrypoint.sh | tela, VNC e serviços da imagem | 1 | – | 2 | – |
| conmon | orquestrador e podman | 1 | 1 | 1 | – |
| **total** | | **658** | **1345** | **526** | **1225** |

## Carga speedometer

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | 689 ± 88 | 567 ± 29 | 0.983 | 30 |
| selenium-grid-4-classic 4.51.0 | pss | 869 ± 152 | 556 ± 50 | 0.948 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 1081 ± 97 | 563 ± 32 | 0.979 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | 640 ± 156 | 802 ± 66 | 0.967 | 24 |
| selenium-grid-4-dynamic 4.51.0 | pss | 842 ± 223 | 764 ± 94 | 0.928 | 24 |
| selenium-grid-4-dynamic 4.51.0 | vm | 1077 ± 171 | 779 ± 72 | 0.958 | 24 |
| selenoid-ng | cgroup | 88 ± 83 | 687 ± 29 | 0.990 | 26 |
| selenoid-ng | pss | 279 ± 161 | 644 ± 57 | 0.957 | 26 |
| selenoid-ng | vm | 616 ± 104 | 674 ± 37 | 0.983 | 26 |
| selenoid-original | cgroup | 78 ± 78 | 654 ± 29 | 0.989 | 27 |
| selenoid-original | pss | 188 ± 107 | 612 ± 39 | 0.976 | 27 |
| selenoid-original | vm | 461 ± 90 | 666 ± 33 | 0.986 | 27 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | 1.022 ± 0.519 | 0.610 ± 0.171 | 0.655 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 0.928 ± 0.439 | 0.759 ± 0.145 | 0.804 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | 0.797 ± 0.554 | 0.720 ± 0.234 | 0.648 | 24 |
| selenium-grid-4-dynamic 4.51.0 | vm | 0.606 ± 0.396 | 1.021 ± 0.167 | 0.879 | 24 |
| selenoid-ng | cgroup | 0.885 ± 0.537 | 0.690 ± 0.191 | 0.697 | 26 |
| selenoid-ng | vm | 0.794 ± 0.445 | 0.826 ± 0.159 | 0.828 | 26 |
| selenoid-original | cgroup | 0.644 ± 0.405 | 0.815 ± 0.149 | 0.835 | 27 |
| selenoid-original | vm | 0.614 ± 0.354 | 0.874 ± 0.130 | 0.884 | 27 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | memoria | cgroup | 6 | 30 | 7.83 | 4, 24 | < 0.001 * | 96.0 | 93.9 | -85 | -34 | -143 (5) | -1.75 | 0.092 |
| selenium-grid-4-classic 4.51.0 | memoria | pss | 6 | 30 | 42.85 | 4, 24 | < 0.001 * | 207.3 | 86.7 | -268 | +59 | -295 (5) | -0.70 | 0.492 |
| selenium-grid-4-classic 4.51.0 | memoria | vm | 6 | 30 | 14.43 | 4, 24 | < 0.001 * | 119.2 | 85.9 | -111 | -37 | -171 (5) | -1.82 | 0.079 |
| selenium-grid-4-classic 4.51.0 | processador | cgroup | 6 | 30 | 982.81 | 4, 24 | < 0.001 * | 0.754 | 0.066 | -1.014 | +0.170 | -0.956 (5) | 0.24 | 0.816 |
| selenium-grid-4-classic 4.51.0 | processador | vm | 6 | 30 | 58428.65 | 4, 24 | < 0.001 * | 0.640 | 0.007 | -0.893 | +0.184 | -0.745 (5) | 0.77 | 0.445 |
| selenium-grid-4-dynamic 4.51.0 | memoria | cgroup | 5 | 24 | 104.72 | 3, 19 | < 0.001 * | 200.0 | 55.3 | -101 | -32 | -327 (4) | -3.52 | 0.002 |
| selenium-grid-4-dynamic 4.51.0 | memoria | pss | 5 | 24 | 422.42 | 3, 19 | < 0.001 * | 292.7 | 40.3 | -302 | +124 | -446 (4) | -1.10 | 0.283 |
| selenium-grid-4-dynamic 4.51.0 | memoria | vm | 5 | 24 | 179.14 | 3, 19 | < 0.001 * | 222.1 | 46.9 | -140 | -25 | -365 (4) | -2.63 | 0.015 |
| selenium-grid-4-dynamic 4.51.0 | processador | cgroup | 5 | 24 | 451.65 | 3, 19 | < 0.001 * | 0.727 | 0.097 | -0.792 | +0.305 | -0.984 (4) | -0.01 | 0.993 |
| selenium-grid-4-dynamic 4.51.0 | processador | vm | 5 | 24 | 1431.23 | 3, 19 | < 0.001 * | 0.522 | 0.039 | -0.579 | +0.243 | -0.704 (4) | 0.02 | 0.986 |
| selenoid-ng | memoria | cgroup | 6 | 26 | 5.85 | 4, 20 | 0.003 * | 84.7 | 89.3 | -71 | +35 | -177 (5) | -2.48 | 0.021 |
| selenoid-ng | memoria | pss | 6 | 26 | 45.02 | 4, 20 | < 0.001 * | 213.6 | 81.1 | -257 | +140 | -410 (5) | -0.27 | 0.791 |
| selenoid-ng | memoria | vm | 6 | 26 | 5.65 | 4, 20 | 0.003 * | 106.4 | 114.1 | -113 | +48 | -218 (5) | -1.01 | 0.322 |
| selenoid-ng | processador | cgroup | 6 | 26 | 460.75 | 4, 20 | < 0.001 * | 0.747 | 0.089 | -0.885 | +0.211 | -1.209 (5) | -0.27 | 0.788 |
| selenoid-ng | processador | vm | 6 | 26 | 105281.15 | 4, 20 | < 0.001 * | 0.623 | 0.005 | -0.768 | +0.221 | -0.937 (5) | 0.14 | 0.888 |
| selenoid-original | memoria | cgroup | 6 | 27 | 4.88 | 4, 21 | 0.006 * | 75.5 | 88.8 | -49 | -27 | -214 (5) | -2.18 | 0.039 |
| selenoid-original | memoria | pss | 6 | 27 | 14.40 | 4, 21 | < 0.001 * | 128.7 | 88.1 | -152 | +57 | -327 (5) | -0.95 | 0.349 |
| selenoid-original | memoria | vm | 6 | 27 | 7.45 | 4, 21 | < 0.001 * | 97.0 | 92.3 | -66 | -28 | -278 (5) | -1.67 | 0.106 |
| selenoid-original | processador | cgroup | 6 | 27 | 201.80 | 4, 21 | < 0.001 * | 0.561 | 0.103 | -0.644 | +0.110 | -1.248 (5) | -0.15 | 0.882 |
| selenoid-original | processador | vm | 6 | 27 | 27132.78 | 4, 21 | < 0.001 * | 0.496 | 0.008 | -0.595 | +0.122 | -1.002 (5) | 0.04 | 0.967 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | frio | 3 | 1.43 (1.30–1.52) | 0.38 (0.35–0.51) | 0.23 (0.11–0.26) | 0.24 (0.05–0.26) |
| selenium-grid-4-classic 4.51.0 | quente | 75 | 1.03 (0.73–2.37) | 0.53 (0.30–1.43) | 0.25 (0.02–0.69) | 0.27 (0.04–0.84) |
| selenium-grid-4-dynamic 4.51.0 | frio | 3 | 8.25 (8.09–8.44) | 0.37 (0.33–0.48) | 0.20 (0.06–0.22) | 0.10 (0.10–0.10) |
| selenium-grid-4-dynamic 4.51.0 | quente | 46 | 8.30 (6.79–20.53) | 0.53 (0.31–3.54) | 0.23 (0.06–1.88) | 0.28 (0.08–5.18) |
| selenoid-ng | frio | 3 | 2.24 (2.23–2.40) | 0.46 (0.31–0.48) | 0.06 (0.01–0.21) | 0.11 (0.09–0.15) |
| selenoid-ng | quente | 59 | 1.99 (1.56–4.34) | 0.49 (0.26–1.38) | 0.20 (0.01–0.72) | 0.12 (0.01–0.45) |
| selenoid-original | frio | 3 | 4.59 (4.00–4.68) | 0.25 (0.25–0.27) | 0.24 (0.01–0.25) | 0.11 (0.09–0.19) |
| selenoid-original | quente | 60 | 3.39 (2.72–5.36) | 0.35 (0.22–1.31) | 0.23 (0.01–0.68) | 0.12 (0.01–0.47) |

### Estado do benchmark ao fim da janela

| Grade | Cache | rodadas | sessões que terminaram antes do fim | estados vistos |
|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | frio | 3 | 0 | #running Charts-chartjs 165 / 2900; #running Charts-observable-plot 164 / 2900; #running NewsSite-Nuxt 157 / 2900 |
| selenium-grid-4-classic 4.51.0 | quente | 30 | 0 | #running Editor-CodeMirror 333 / 2900; #running Editor-TipTap 161 / 2900; #running Editor-TipTap 334 / 2900; #running Ne |
| selenium-grid-4-dynamic 4.51.0 | frio | 3 | 0 | #running Charts-observable-plot 164 / 2900; #running Editor-CodeMirror 159 / 2900; #running NewsSite-Nuxt 157 / 2900 |
| selenium-grid-4-dynamic 4.51.0 | quente | 24 | 0 | #running Charts-chartjs 514 / 2900; #running Charts-observable-plot 106 / 2900; #running Charts-observable-plot 48 / 290 |
| selenoid-ng | frio | 3 | 0 | #running Charts-chartjs 165 / 2900; #running Charts-chartjs 166 / 2900 |
| selenoid-ng | quente | 26 | 0 | #running Charts-chartjs 167 / 2900; #running Charts-chartjs 282 / 2900; #running Charts-chartjs 340 / 2900; #running Cha |
| selenoid-original | frio | 3 | 0 | #running TodoMVC-React-Complex-DOM 126 / 2900; #running TodoMVC-React-Complex-DOM 127 / 2900; #running TodoMVC-React-Red |
| selenoid-original | quente | 27 | 0 | #running Charts-observable-plot 222 / 2900; #running Charts-observable-plot 278 / 2900; #running Charts-observable-plot  |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng | selenium-grid-4-dynamic 4.51.0 | selenoid-original | selenium-grid-4-classic 4.51.0 |
|---|---|---|---|---|---|
| selenium-node-chrome.service | nó Java do Grid (no clássico inclui o navegador) | – | – | – | 1285 |
| renderer | navegador: renderizador | 649 | 494 | 452 | – |
| selenium-hub.service | orquestrador e podman | – | 290 | – | 250 |
| selenium-node-docker.service | orquestrador e podman | – | 241 | – | – |
| java | nó Java do Grid (no clássico inclui o navegador) | – | 167 | – | – |
| chrome | navegador: processo principal | 121 | 126 | 134 | – |
| gpu-process | navegador: GPU | 41 | 116 | 48 | – |
| Xvfb | tela, VNC e serviços da imagem | 80 | 39 | 69 | – |
| podman.service | orquestrador e podman | 74 | – | 10 | – |
| python3 | tela, VNC e serviços da imagem | – | 65 | – | – |
| utility | navegador: utilitários e zygote | 54 | 54 | 48 | – |
| zygote | navegador: utilitários e zygote | 41 | 38 | 30 | – |
| selenoid-ui-upstream.service | orquestrador e podman | – | – | 21 | – |
| supervisord | tela, VNC e serviços da imagem | – | 18 | – | – |
| selenoid-grid.service | orquestrador e podman | 18 | – | – | – |
| chromedriver | tela, VNC e serviços da imagem | 15 | 15 | 12 | – |
| x11vnc | tela, VNC e serviços da imagem | – | 13 | – | – |
| selenoid-upstream.service | orquestrador e podman | – | – | 13 | – |
| devtools | tela, VNC e serviços da imagem | 9 | – | 8 | – |
| xseld | tela, VNC e serviços da imagem | 9 | – | 7 | – |
| fluxbox | tela, VNC e serviços da imagem | 7 | 8 | 7 | – |
| fileserver | tela, VNC e serviços da imagem | 7 | – | 7 | – |
| pulseaudio | tela, VNC e serviços da imagem | – | 6 | 7 | – |
| selenoid-ui.service | orquestrador e podman | 6 | – | – | – |
| bash | tela, VNC e serviços da imagem | – | 4 | – | – |
| chrome_crashpad | navegador: utilitários e zygote | 2 | 2 | 2 | – |
| entrypoint.sh | tela, VNC e serviços da imagem | 2 | – | 2 | – |
| conmon | orquestrador e podman | 1 | 1 | 1 | – |
| **total** | | **1134** | **1696** | **879** | **1535** |

## Carga todomvc

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | 581 ± 12 | 240 ± 4 | 0.998 | 30 |
| selenium-grid-4-classic 4.51.0 | pss | 758 ± 54 | 298 ± 18 | 0.977 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 973 ± 16 | 241 ± 5 | 0.997 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | 506 ± 17 | 509 ± 6 | 0.999 | 30 |
| selenium-grid-4-dynamic 4.51.0 | pss | 704 ± 94 | 536 ± 31 | 0.978 | 30 |
| selenium-grid-4-dynamic 4.51.0 | vm | 895 ± 20 | 507 ± 7 | 0.999 | 30 |
| selenoid-ng | cgroup | 41 ± 11 | 309 ± 3 | 0.999 | 30 |
| selenoid-ng | pss | 185 ± 67 | 292 ± 22 | 0.964 | 30 |
| selenoid-ng | vm | 559 ± 11 | 309 ± 4 | 0.999 | 30 |
| selenoid-original | cgroup | 42 ± 6 | 253 ± 2 | 1.000 | 30 |
| selenoid-original | pss | 163 ± 50 | 257 ± 16 | 0.973 | 30 |
| selenoid-original | vm | 390 ± 6 | 258 ± 2 | 1.000 | 30 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | cgroup | -0.005 ± 0.015 | 0.194 ± 0.005 | 0.996 | 30 |
| selenium-grid-4-classic 4.51.0 | vm | 0.029 ± 0.016 | 0.246 ± 0.005 | 0.997 | 30 |
| selenium-grid-4-dynamic 4.51.0 | cgroup | 0.002 ± 0.011 | 0.219 ± 0.003 | 0.998 | 30 |
| selenium-grid-4-dynamic 4.51.0 | vm | 0.032 ± 0.020 | 0.263 ± 0.007 | 0.996 | 30 |
| selenoid-ng | cgroup | -0.012 ± 0.010 | 0.167 ± 0.003 | 0.997 | 30 |
| selenoid-ng | vm | 0.012 ± 0.012 | 0.211 ± 0.004 | 0.998 | 30 |
| selenoid-original | cgroup | -0.001 ± 0.002 | 0.076 ± 0.001 | 0.999 | 30 |
| selenoid-original | vm | 0.016 ± 0.004 | 0.090 ± 0.001 | 0.998 | 30 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | memoria | cgroup | 6 | 30 | 0.10 | 4, 24 | 0.980 | 2.3 | 19.4 | +1 | -2 | -3 (5) | -0.07 | 0.941 |
| selenium-grid-4-classic 4.51.0 | memoria | pss | 6 | 30 | 138.47 | 4, 24 | < 0.001 * | 77.1 | 17.9 | -130 | +98 | -58 (5) | 2.00 | 0.055 |
| selenium-grid-4-classic 4.51.0 | memoria | vm | 6 | 30 | 0.06 | 4, 24 | 0.993 | 2.3 | 25.4 | -3 | +3 | -1 (5) | 0.16 | 0.874 |
| selenium-grid-4-classic 4.51.0 | processador | cgroup | 6 | 30 | 2.00 | 4, 24 | 0.127 | 0.011 | 0.021 | +0.012 | -0.013 | +0.008 (5) | -1.08 | 0.290 |
| selenium-grid-4-classic 4.51.0 | processador | vm | 6 | 30 | 1.76 | 4, 24 | 0.170 | 0.011 | 0.022 | +0.009 | -0.009 | +0.004 (5) | -1.74 | 0.093 |
| selenium-grid-4-dynamic 4.51.0 | memoria | cgroup | 6 | 30 | 0.12 | 4, 24 | 0.974 | 3.5 | 27.9 | +1 | -5 | -4 (5) | -0.17 | 0.869 |
| selenium-grid-4-dynamic 4.51.0 | memoria | pss | 6 | 30 | 185.56 | 4, 24 | < 0.001 * | 134.8 | 27.1 | -196 | +99 | -184 (5) | 0.14 | 0.891 |
| selenium-grid-4-dynamic 4.51.0 | memoria | vm | 6 | 30 | 0.55 | 4, 24 | 0.701 | 8.4 | 31.1 | -7 | -3 | -11 (5) | -0.05 | 0.959 |
| selenium-grid-4-dynamic 4.51.0 | processador | cgroup | 6 | 30 | 4.04 | 4, 24 | 0.012 * | 0.010 | 0.013 | +0.003 | -0.012 | -0.012 (5) | -2.22 | 0.035 |
| selenium-grid-4-dynamic 4.51.0 | processador | vm | 6 | 30 | 4.85 | 4, 24 | 0.005 * | 0.019 | 0.024 | -0.005 | -0.015 | -0.031 (5) | -2.80 | 0.009 |
| selenoid-ng | memoria | cgroup | 6 | 30 | 36.92 | 4, 24 | < 0.001 * | 14.2 | 6.4 | -24 | +19 | -13 (5) | 2.01 | 0.054 |
| selenoid-ng | memoria | pss | 6 | 30 | 2367.36 | 4, 24 | < 0.001 * | 96.9 | 5.5 | -164 | +127 | -73 (5) | 2.11 | 0.044 |
| selenoid-ng | memoria | vm | 6 | 30 | 11.74 | 4, 24 | < 0.001 * | 13.0 | 10.4 | -20 | +16 | -15 (5) | 1.37 | 0.183 |
| selenoid-ng | processador | cgroup | 6 | 30 | 2.80 | 4, 24 | 0.049 * | 0.008 | 0.013 | +0.012 | -0.007 | +0.010 (5) | -0.86 | 0.398 |
| selenoid-ng | processador | vm | 6 | 30 | 2.13 | 4, 24 | 0.108 | 0.009 | 0.016 | +0.013 | -0.008 | +0.009 (5) | -1.31 | 0.200 |
| selenoid-original | memoria | cgroup | 6 | 30 | 24.81 | 4, 24 | < 0.001 * | 7.5 | 4.1 | -13 | +9 | -6 (5) | 1.43 | 0.163 |
| selenoid-original | memoria | pss | 6 | 30 | 2284.16 | 4, 24 | < 0.001 * | 72.3 | 4.1 | -122 | +94 | -51 (5) | 2.03 | 0.052 |
| selenoid-original | memoria | vm | 6 | 30 | 13.07 | 4, 24 | < 0.001 * | 6.7 | 5.1 | -10 | +7 | -8 (5) | 0.03 | 0.980 |
| selenoid-original | processador | cgroup | 6 | 30 | 1.17 | 4, 24 | 0.351 | 0.001 | 0.003 | +0.002 | -0.001 | +0.002 (5) | -2.32 | 0.028 |
| selenoid-original | processador | vm | 6 | 30 | 0.72 | 4, 24 | 0.584 | 0.002 | 0.006 | +0.003 | -0.001 | +0.002 (5) | -1.74 | 0.094 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | frio | 3 | 1.33 (1.32–1.66) | 0.23 (0.22–0.23) | 0.02 (0.02–0.02) | 0.01 (0.01–0.02) |
| selenium-grid-4-classic 4.51.0 | quente | 75 | 0.79 (0.73–2.11) | 0.20 (0.17–0.33) | 0.02 (0.01–0.04) | 0.01 (0.01–0.03) |
| selenium-grid-4-dynamic 4.51.0 | frio | 3 | 8.49 (8.19–8.51) | 0.26 (0.25–0.27) | 0.02 (0.02–0.02) | 0.02 (0.02–0.02) |
| selenium-grid-4-dynamic 4.51.0 | quente | 75 | 6.97 (6.59–8.92) | 0.26 (0.21–0.53) | 0.02 (0.02–0.04) | 0.02 (0.02–0.05) |
| selenoid-ng | frio | 3 | 2.33 (2.31–2.48) | 0.20 (0.20–0.22) | 0.03 (0.02–0.03) | 0.02 (0.01–0.02) |
| selenoid-ng | quente | 75 | 1.55 (1.44–2.23) | 0.21 (0.17–0.32) | 0.02 (0.01–0.06) | 0.01 (0.01–0.05) |
| selenoid-original | frio | 3 | 4.44 (4.01–4.62) | 0.15 (0.15–0.16) | 0.02 (0.02–0.02) | 0.01 (0.01–0.01) |
| selenoid-original | quente | 75 | 3.21 (2.64–3.91) | 0.13 (0.12–0.16) | 0.02 (0.01–0.04) | 0.01 (0.01–0.03) |

### Ações da carga dirigida (cache quente; por n: mediana entre repetições)

| Grade | n | ações ok por rodada | erros | ações por sessão | latência p50 (s) | p95 (s) | máx (s) |
|---|---|---|---|---|---|---|---|
| selenium-grid-4-classic 4.51.0 | 1 | 30 | 0 | 30 | 0.095 | 0.567 | 0.589 |
| selenium-grid-4-classic 4.51.0 | 2 | 60 | 0 | 30 | 0.104 | 0.579 | 0.600 |
| selenium-grid-4-classic 4.51.0 | 3 | 90 | 0 | 30 | 0.109 | 0.586 | 0.682 |
| selenium-grid-4-classic 4.51.0 | 4 | 120 | 0 | 30 | 0.118 | 0.603 | 0.781 |
| selenium-grid-4-classic 4.51.0 | 5 | 150 | 0 | 30 | 0.124 | 0.645 | 0.953 |
| selenium-grid-4-dynamic 4.51.0 | 1 | 30 | 0 | 30 | 0.120 | 0.583 | 0.630 |
| selenium-grid-4-dynamic 4.51.0 | 2 | 60 | 0 | 30 | 0.122 | 0.589 | 0.616 |
| selenium-grid-4-dynamic 4.51.0 | 3 | 90 | 0 | 30 | 0.129 | 0.592 | 0.665 |
| selenium-grid-4-dynamic 4.51.0 | 4 | 120 | 0 | 30 | 0.139 | 0.614 | 0.755 |
| selenium-grid-4-dynamic 4.51.0 | 5 | 150 | 0 | 30 | 0.142 | 0.617 | 0.749 |
| selenoid-ng | 1 | 30 | 0 | 30 | 0.093 | 0.553 | 0.567 |
| selenoid-ng | 2 | 60 | 0 | 30 | 0.093 | 0.560 | 0.574 |
| selenoid-ng | 3 | 90 | 0 | 30 | 0.094 | 0.565 | 0.607 |
| selenoid-ng | 4 | 120 | 0 | 30 | 0.101 | 0.566 | 0.686 |
| selenoid-ng | 5 | 150 | 0 | 30 | 0.111 | 0.576 | 0.670 |
| selenoid-original | 1 | 30 | 0 | 30 | 0.095 | 0.556 | 0.577 |
| selenoid-original | 2 | 60 | 0 | 30 | 0.096 | 0.557 | 0.570 |
| selenoid-original | 3 | 90 | 0 | 30 | 0.096 | 0.558 | 0.574 |
| selenoid-original | 4 | 120 | 0 | 30 | 0.095 | 0.557 | 0.575 |
| selenoid-original | 5 | 150 | 0 | 30 | 0.096 | 0.559 | 0.572 |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng | selenium-grid-4-dynamic 4.51.0 | selenoid-original | selenium-grid-4-classic 4.51.0 |
|---|---|---|---|---|---|
| selenium-node-chrome.service | nó Java do Grid (no clássico inclui o navegador) | – | – | – | 876 |
| selenium-hub.service | orquestrador e podman | – | 248 | – | 252 |
| selenium-node-docker.service | orquestrador e podman | – | 221 | – | – |
| java | nó Java do Grid (no clássico inclui o navegador) | – | 171 | – | – |
| chrome | navegador: processo principal | 129 | 131 | 135 | – |
| renderer | navegador: renderizador | 132 | 130 | 87 | – |
| utility | navegador: utilitários e zygote | 52 | 112 | 45 | – |
| gpu-process | navegador: GPU | 32 | 104 | 42 | – |
| Xvfb | tela, VNC e serviços da imagem | 79 | 39 | 69 | – |
| podman.service | orquestrador e podman | 72 | – | 10 | – |
| python3 | tela, VNC e serviços da imagem | – | 65 | – | – |
| zygote | navegador: utilitários e zygote | 42 | 34 | 30 | – |
| selenoid-ui-upstream.service | orquestrador e podman | – | – | 25 | – |
| supervisord | tela, VNC e serviços da imagem | – | 18 | – | – |
| selenoid-upstream.service | orquestrador e podman | – | – | 16 | – |
| selenoid-grid.service | orquestrador e podman | 15 | – | – | – |
| chromedriver | tela, VNC e serviços da imagem | 15 | 15 | 12 | – |
| x11vnc | tela, VNC e serviços da imagem | – | 13 | – | – |
| xseld | tela, VNC e serviços da imagem | 11 | – | 7 | – |
| devtools | tela, VNC e serviços da imagem | 9 | – | 8 | – |
| fileserver | tela, VNC e serviços da imagem | 9 | – | 7 | – |
| fluxbox | tela, VNC e serviços da imagem | 7 | 8 | 7 | – |
| pulseaudio | tela, VNC e serviços da imagem | – | 6 | 7 | – |
| selenoid-ui.service | orquestrador e podman | 5 | – | – | – |
| bash | tela, VNC e serviços da imagem | – | 4 | – | – |
| chrome_crashpad | navegador: utilitários e zygote | 2 | 2 | 2 | – |
| entrypoint.sh | tela, VNC e serviços da imagem | 1 | – | 1 | – |
| conmon | orquestrador e podman | 1 | 1 | 1 | – |
| **total** | | **613** | **1323** | **512** | **1127** |

## Série curta com autenticação Basic na Flotilha (custo do bcrypt por requisição)

| Carga | n | memória A (MiB) | processador grupos (núcleos) | ações ok | latência p50 (s) | p95 (s) |
|---|---|---|---|---|---|---|
| todomvc | 0 | 17 | 0.000 | 0 | nan | nan |
| todomvc | 1 | 367 | 0.664 | 30 | 0.970 | 1.880 |
| todomvc | 2 | 673 | 1.350 | 60 | 0.976 | 1.892 |
| todomvc | 3 | 974 | 2.010 | 90 | 1.000 | 1.985 |
| todomvc | 4 | 1268 | 2.676 | 120 | 1.074 | 2.095 |
| todomvc | 5 | 1580 | 3.222 | 150 | 1.410 | 2.554 |

## Versões superadas (nos CSVs; fora das tabelas acima e das figuras)

- nenhuma

## Séries com swap na VM (no CSV, fora do ajuste e das figuras; refeitas sem swap)

- 2026-10-21/motionmark/selenoid-ng
- 2026-10-21/speedometer/selenoid-ng
- 2026-10-21/todomvc/selenoid-ng
- 2026-10-21T192859/speedometer/selenoid-ng
- 2026-10-21T193212/motionmark/selenoid-ng
- 2026-10-21T193725/todomvc/selenoid-ng
- 2026-10-21T194446/todomvc/selenoid-ng
- 2026-10-22/speedometer/selenoid-ng
- 2026-10-22T163747/speedometer/selenoid-ng

## Rodadas com falha (no CSV, fora do ajuste e das figuras)

- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n4-r4 (4/4 sessões; falha no roteiro)
- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n5-r1 (5/5 sessões; falha no roteiro)
- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n5-r2 (5/5 sessões; falha no roteiro)
- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n5-r3 (4/5 sessões; falha no roteiro)
- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n5-r4 (5/5 sessões; falha no roteiro)
- 2026-10-21/speedometer/selenium-grid-4-dynamic/quente-n5-r5 (5/5 sessões; falha no roteiro)
- 2026-10-22/motionmark/selenoid-ng/quente-n3-r4 (2/3 sessões; falha no roteiro)
- 2026-10-22/motionmark/selenoid-ng/quente-n4-r1 (3/4 sessões; falha no roteiro)
- 2026-10-22T184223/speedometer/selenoid-ng/quente-n2-r3 (1/2 sessões; falha no roteiro)
- 2026-10-22T184223/speedometer/selenoid-ng/quente-n4-r3 (4/4 sessões; falha no roteiro)
- 2026-10-22T184223/speedometer/selenoid-ng/quente-n5-r1 (5/5 sessões; falha no roteiro)
- 2026-10-22T184223/speedometer/selenoid-ng/quente-n5-r3 (5/5 sessões; falha no roteiro)
- 2026-10-24/speedometer/selenoid-original/quente-n5-r2 (5/5 sessões; falha no roteiro)
- 2026-10-24/speedometer/selenoid-original/quente-n5-r3 (5/5 sessões; falha no roteiro)
- 2026-10-24/speedometer/selenoid-original/quente-n5-r4 (5/5 sessões; falha no roteiro)
