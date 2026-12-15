# Campanha 1 — gerado por analise/regerar.py

Repetições no ajuste e nas figuras: todas (DESCARTAR_PRIMEIRA_REPETICAO = False). Série com autenticação Basic: só nos CSVs e na tabela própria. Rodada dirigida com sessão abaixo de 80% das ações possíveis: fora do ajuste (carga não sustentada).

## Carga motionmark

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | 28 ± 6 | 314 ± 2 | 1.000 | 26 |
| selenoid-ng | pss | 150 ± 54 | 333 ± 19 | 0.982 | 26 |
| selenoid-ng | vm | 509 ± 6 | 315 ± 2 | 1.000 | 26 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | -0.021 ± 0.010 | 0.510 ± 0.004 | 1.000 | 26 |
| selenoid-ng | vm | 0.006 ± 0.011 | 0.530 ± 0.004 | 1.000 | 26 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenoid-ng | memoria | cgroup | 6 | 26 | 1.94 | 4, 20 | 0.143 | 4.3 | 7.8 | -6 | +7 | +0 (5) | -0.73 | 0.472 |
| selenoid-ng | memoria | pss | 6 | 26 | 150.45 | 4, 20 | < 0.001 * | 75.0 | 15.6 | -116 | +92 | -54 (5) | 1.93 | 0.065 |
| selenoid-ng | memoria | vm | 6 | 26 | 2.29 | 4, 20 | 0.095 | 5.1 | 8.5 | -6 | +6 | +2 (5) | 0.06 | 0.955 |
| selenoid-ng | processador | cgroup | 6 | 26 | 62.60 | 4, 20 | < 0.001 * | 0.014 | 0.004 | +0.021 | -0.017 | +0.009 (5) | 1.50 | 0.146 |
| selenoid-ng | processador | vm | 6 | 26 | 32.28 | 4, 20 | < 0.001 * | 0.014 | 0.006 | +0.022 | -0.020 | +0.008 (5) | 2.56 | 0.017 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenoid-ng | frio | 3 | 2.04 (1.97–2.13) | 0.26 (0.25–0.26) | 0.21 (0.20–0.22) | 0.02 (0.02–0.02) |
| selenoid-ng | quente | 59 | 1.64 (1.47–2.77) | 0.31 (0.21–0.84) | 0.21 (0.03–0.36) | 0.02 (0.01–0.33) |

### Estado do benchmark ao fim da janela

| Grade | Cache | rodadas | sessões que terminaram antes do fim | estados vistos |
|---|---|---|---|---|
| selenoid-ng | frio | 3 | 0 | test-container |
| selenoid-ng | quente | 26 | 0 | test-container |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng |
|---|---|---|
| renderer | navegador: renderizador | 193 |
| chrome | navegador: processo principal | 119 |
| utility | navegador: utilitários e zygote | 54 |
| zygote | navegador: utilitários e zygote | 41 |
| Xvfb | tela, VNC e serviços da imagem | 35 |
| gpu-process | navegador: GPU | 34 |
| selenoid-grid.service | orquestrador e podman | 20 |
| chromedriver | tela, VNC e serviços da imagem | 15 |
| selenoid-ui.service | orquestrador e podman | 13 |
| podman.service | orquestrador e podman | 10 |
| devtools | tela, VNC e serviços da imagem | 9 |
| fileserver | tela, VNC e serviços da imagem | 9 |
| xseld | tela, VNC e serviços da imagem | 9 |
| fluxbox | tela, VNC e serviços da imagem | 8 |
| chrome_crashpad | navegador: utilitários e zygote | 2 |
| entrypoint.sh | tela, VNC e serviços da imagem | 2 |
| conmon | orquestrador e podman | 1 |
| **total** | | **573** |

## Carga speedometer

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | 88 ± 96 | 646 ± 33 | 0.984 | 29 |
| selenoid-ng | pss | 233 ± 126 | 613 ± 43 | 0.969 | 29 |
| selenoid-ng | vm | 586 ± 98 | 646 ± 33 | 0.983 | 29 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | 0.978 ± 0.530 | 0.641 ± 0.181 | 0.663 | 29 |
| selenoid-ng | vm | 0.860 ± 0.428 | 0.783 ± 0.146 | 0.818 | 29 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenoid-ng | memoria | cgroup | 6 | 29 | 1.19 | 4, 23 | 0.340 | 57.2 | 141.1 | -67 | +27 | -55 (5) | -1.72 | 0.098 |
| selenoid-ng | memoria | pss | 6 | 29 | 8.97 | 4, 23 | < 0.001 * | 141.9 | 127.6 | -205 | +107 | -198 (5) | -0.65 | 0.520 |
| selenoid-ng | memoria | vm | 6 | 29 | 2.35 | 4, 23 | 0.084 | 76.1 | 133.5 | -92 | +31 | -103 (5) | -1.72 | 0.097 |
| selenoid-ng | processador | cgroup | 6 | 29 | 244.78 | 4, 23 | < 0.001 * | 0.755 | 0.130 | -0.977 | +0.171 | -1.128 (5) | 0.14 | 0.888 |
| selenoid-ng | processador | vm | 6 | 29 | 211.96 | 4, 23 | < 0.001 * | 0.608 | 0.112 | -0.834 | +0.193 | -0.786 (5) | 0.90 | 0.376 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenoid-ng | frio | 3 | 2.16 (2.08–2.25) | 0.34 (0.32–0.45) | 0.16 (0.01–0.21) | 0.06 (0.01–0.06) |
| selenoid-ng | quente | 70 | 1.90 (1.45–4.40) | 0.49 (0.28–1.70) | 0.18 (0.01–0.56) | 0.14 (0.01–0.53) |

### Estado do benchmark ao fim da janela

| Grade | Cache | rodadas | sessões que terminaram antes do fim | estados vistos |
|---|---|---|---|---|
| selenoid-ng | frio | 3 | 0 | #running Charts-observable-plot 163 / 2900; #running Editor-TipTap 161 / 2900 |
| selenoid-ng | quente | 29 | 0 | #running Charts-chartjs 281 / 2900; #running Charts-chartjs 283 / 2900; #running Charts-chartjs 341 / 2900; #running Cha |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng |
|---|---|---|
| renderer | navegador: renderizador | 595 |
| chrome | navegador: processo principal | 122 |
| utility | navegador: utilitários e zygote | 53 |
| zygote | navegador: utilitários e zygote | 41 |
| gpu-process | navegador: GPU | 41 |
| Xvfb | tela, VNC e serviços da imagem | 35 |
| selenoid-grid.service | orquestrador e podman | 18 |
| chromedriver | tela, VNC e serviços da imagem | 14 |
| xseld | tela, VNC e serviços da imagem | 11 |
| podman.service | orquestrador e podman | 10 |
| selenoid-ui.service | orquestrador e podman | 10 |
| fluxbox | tela, VNC e serviços da imagem | 7 |
| devtools | tela, VNC e serviços da imagem | 7 |
| fileserver | tela, VNC e serviços da imagem | 7 |
| chrome_crashpad | navegador: utilitários e zygote | 2 |
| entrypoint.sh | tela, VNC e serviços da imagem | 2 |
| conmon | orquestrador e podman | 1 |
| **total** | | **976** |

## Carga todomvc

### M(n) = M0 + n·m por grade e método (cache quente; MiB; ± = IC 95%)

| Grade | Método | M0 | m por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | 34 ± 8 | 252 ± 3 | 0.999 | 30 |
| selenoid-ng | pss | 155 ± 51 | 269 ± 17 | 0.975 | 30 |
| selenoid-ng | vm | 520 ± 9 | 250 ± 3 | 0.999 | 30 |
| selenoid-ng-e68c68d | cgroup | 46 ± 20 | 308 ± 7 | 0.999 | 12 |
| selenoid-ng-e68c68d | pss | 205 ± 128 | 295 ± 42 | 0.960 | 12 |
| selenoid-ng-e68c68d | vm | 552 ± 25 | 307 ± 8 | 0.999 | 12 |
| selenoid-original | cgroup | 39 ± 11 | 252 ± 4 | 1.000 | 12 |
| selenoid-original | pss | 159 ± 90 | 257 ± 30 | 0.973 | 12 |
| selenoid-original | vm | 415 ± 14 | 257 ± 5 | 0.999 | 12 |
| selenoid-original-religada | cgroup | 38 ± 10 | 253 ± 3 | 1.000 | 12 |
| selenoid-original-religada | pss | 158 ± 88 | 257 ± 29 | 0.975 | 12 |
| selenoid-original-religada | vm | 385 ± 12 | 257 ± 4 | 1.000 | 12 |

### C(n) = c0 + n·c por grade e método (cache quente; núcleos; ± = IC 95%)

| Grade | Método | c0 | c por sessão | R² | pontos |
|---|---|---|---|---|---|
| selenoid-ng | cgroup | -0.011 ± 0.008 | 0.102 ± 0.003 | 0.996 | 30 |
| selenoid-ng | vm | 0.015 ± 0.010 | 0.121 ± 0.003 | 0.995 | 30 |
| selenoid-ng-e68c68d | cgroup | -0.012 ± 0.012 | 0.167 ± 0.004 | 0.999 | 12 |
| selenoid-ng-e68c68d | vm | 0.011 ± 0.015 | 0.213 ± 0.005 | 0.999 | 12 |
| selenoid-original | cgroup | -0.009 ± 0.007 | 0.092 ± 0.002 | 0.999 | 12 |
| selenoid-original | vm | 0.006 ± 0.009 | 0.111 ± 0.003 | 0.998 | 12 |
| selenoid-original-religada | cgroup | -0.009 ± 0.007 | 0.093 ± 0.002 | 0.999 | 12 |
| selenoid-original-religada | vm | 0.008 ± 0.011 | 0.111 ± 0.004 | 0.998 | 12 |

### Falta de ajuste e constância da variância das retas acima (cache quente; Kutner et al., 2005, seções 3.7 e 3.6)

Réplica = as rodadas repetidas num mesmo n, exatamente as que entram no ajuste acima (nenhuma coleta a mais). Teste F de falta de ajuste: SSE = SSPE + SSLF, F* = MSLF/MSPE com c − 2 e n − c graus de liberdade (c = níveis de n presentes, n = rodadas); `*` = p < 0,05, as médias por nível fogem da reta. Brown-Forsythe: resíduos da reta em dois grupos (n ≤ 2 × n ≥ 3), desvio absoluto em torno da mediana do grupo, t* de duas amostras com n − 2 graus de liberdade (p bilateral); p < 0,05 = a variância do erro muda com n. A VM tem quatro núcleos: sob a carga speedometer o processador satura em quatro e cinco sessões (e já encosta no teto em três), e a falta de ajuste de C(n) aí é do teto, não do método. Desvio da reta (RMS) = √(SSLF/n), distância quadrática média das médias por nível à reta, na unidade da grandeza (MiB ou núcleos); erro puro (DP) = √MSPE, dispersão entre rodadas de um mesmo n; média − reta em n = 0, n = 1 e n máx = onde a curva se afasta da reta (positivo: acima da reta).

| Grade | Grandeza | Método | níveis | rodadas | F* | gl | p | desvio da reta (RMS) | erro puro (DP) | média − reta, n = 0 | média − reta, n = 1 | média − reta, n máx | BF t* | BF p |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| selenoid-ng | memoria | cgroup | 6 | 30 | 4.18 | 4, 24 | 0.010 * | 7.5 | 10.0 | -12 | +8 | -3 (5) | 0.63 | 0.533 |
| selenoid-ng | memoria | pss | 6 | 30 | 125.80 | 4, 24 | < 0.001 * | 72.6 | 17.7 | -122 | +93 | -46 (5) | 2.42 | 0.022 |
| selenoid-ng | memoria | vm | 6 | 30 | 3.56 | 4, 24 | 0.021 * | 7.9 | 11.4 | -9 | +8 | +5 (5) | -0.22 | 0.830 |
| selenoid-ng | processador | cgroup | 6 | 30 | 11.76 | 4, 24 | < 0.001 * | 0.009 | 0.007 | +0.011 | -0.006 | +0.014 (5) | -2.03 | 0.052 |
| selenoid-ng | processador | vm | 6 | 30 | 8.43 | 4, 24 | < 0.001 * | 0.011 | 0.010 | +0.012 | -0.008 | +0.016 (5) | -2.33 | 0.027 |
| selenoid-ng-e68c68d | memoria | cgroup | 6 | 12 | 67.60 | 4, 6 | < 0.001 * | 16.2 | 3.4 | -27 | +22 | -13 (5) | 1.46 | 0.176 |
| selenoid-ng-e68c68d | memoria | pss | 6 | 12 | 2554.17 | 4, 6 | < 0.001 * | 102.4 | 3.5 | -173 | +134 | -74 (5) | 1.26 | 0.236 |
| selenoid-ng-e68c68d | memoria | vm | 6 | 12 | 13.73 | 4, 6 | 0.004 * | 19.0 | 8.9 | -32 | +25 | -15 (5) | 1.44 | 0.180 |
| selenoid-ng-e68c68d | processador | cgroup | 6 | 12 | 9.54 | 4, 6 | 0.009 * | 0.009 | 0.005 | +0.012 | -0.006 | +0.012 (5) | -0.47 | 0.645 |
| selenoid-ng-e68c68d | processador | vm | 6 | 12 | 6.62 | 4, 6 | 0.022 * | 0.011 | 0.007 | +0.014 | -0.006 | +0.015 (5) | -0.63 | 0.541 |
| selenoid-original | memoria | cgroup | 6 | 12 | 30.36 | 4, 6 | < 0.001 * | 8.6 | 2.7 | -14 | +9 | -9 (5) | 0.60 | 0.561 |
| selenoid-original | memoria | pss | 6 | 12 | 2207.16 | 4, 6 | < 0.001 * | 72.4 | 2.7 | -122 | +93 | -54 (5) | 1.18 | 0.265 |
| selenoid-original | memoria | vm | 6 | 12 | 8.16 | 4, 6 | 0.013 * | 10.6 | 6.4 | -15 | +6 | -14 (5) | -0.15 | 0.885 |
| selenoid-original | processador | cgroup | 6 | 12 | 45.88 | 4, 6 | < 0.001 * | 0.006 | 0.001 | +0.009 | -0.008 | +0.003 (5) | 1.79 | 0.104 |
| selenoid-original | processador | vm | 6 | 12 | 38.63 | 4, 6 | < 0.001 * | 0.007 | 0.002 | +0.012 | -0.010 | +0.005 (5) | 1.80 | 0.102 |
| selenoid-original-religada | memoria | cgroup | 6 | 12 | 5.02 | 4, 6 | 0.040 * | 7.0 | 5.4 | -11 | +11 | -2 (5) | 1.20 | 0.257 |
| selenoid-original-religada | memoria | pss | 6 | 12 | 712.34 | 4, 6 | < 0.001 * | 70.5 | 4.6 | -119 | +93 | -50 (5) | 1.26 | 0.235 |
| selenoid-original-religada | memoria | vm | 6 | 12 | 4.91 | 4, 6 | 0.042 * | 8.3 | 6.5 | -6 | +10 | -4 (5) | -0.53 | 0.610 |
| selenoid-original-religada | processador | cgroup | 6 | 12 | 28.50 | 4, 6 | < 0.001 * | 0.006 | 0.002 | +0.009 | -0.009 | +0.002 (5) | 1.84 | 0.096 |
| selenoid-original-religada | processador | vm | 6 | 12 | 3.71 | 4, 6 | 0.075 | 0.008 | 0.007 | +0.012 | -0.010 | +0.002 (5) | 0.38 | 0.710 |

### Início por sessão (mediana e extremos, s)

| Grade | Cache | sessões | criação | navegação | título | carga pronta |
|---|---|---|---|---|---|---|
| selenoid-ng | frio | 3 | 2.06 (2.06–2.60) | 0.22 (0.21–0.23) | 0.01 (0.01–0.03) | 0.01 (0.01–0.01) |
| selenoid-ng | quente | 75 | 1.58 (1.34–2.22) | 0.20 (0.17–0.29) | 0.02 (0.01–0.07) | 0.01 (0.01–0.03) |
| selenoid-ng-e68c68d | quente | 30 | 1.46 (1.35–2.23) | 0.21 (0.19–0.26) | 0.02 (0.01–0.04) | 0.02 (0.01–0.05) |
| selenoid-original | quente | 30 | 3.23 (2.64–3.94) | 0.13 (0.11–0.17) | 0.02 (0.01–0.04) | 0.01 (0.01–0.01) |
| selenoid-original-religada | quente | 30 | 3.34 (2.65–4.73) | 0.13 (0.02–0.15) | 0.02 (0.01–0.14) | 0.01 (0.01–0.02) |

### Ações da carga dirigida (cache quente; por n: mediana entre repetições)

| Grade | n | ações ok por rodada | erros | ações por sessão | latência p50 (s) | p95 (s) | máx (s) |
|---|---|---|---|---|---|---|---|
| selenoid-ng | 1 | 30 | 0 | 30 | 0.092 | 0.556 | 0.565 |
| selenoid-ng | 2 | 60 | 0 | 30 | 0.091 | 0.559 | 0.572 |
| selenoid-ng | 3 | 90 | 0 | 30 | 0.093 | 0.559 | 0.577 |
| selenoid-ng | 4 | 120 | 0 | 30 | 0.094 | 0.559 | 0.591 |
| selenoid-ng | 5 | 150 | 0 | 30 | 0.095 | 0.563 | 0.585 |
| selenoid-ng-e68c68d | 1 | 30 | 0 | 30 | 0.093 | 0.556 | 0.564 |
| selenoid-ng-e68c68d | 2 | 60 | 0 | 30 | 0.092 | 0.561 | 0.574 |
| selenoid-ng-e68c68d | 3 | 90 | 0 | 30 | 0.097 | 0.563 | 0.638 |
| selenoid-ng-e68c68d | 4 | 120 | 0 | 30 | 0.104 | 0.564 | 0.620 |
| selenoid-ng-e68c68d | 5 | 150 | 0 | 30 | 0.111 | 0.572 | 0.666 |
| selenoid-original | 1 | 30 | 0 | 30 | 0.097 | 0.558 | 0.572 |
| selenoid-original | 2 | 60 | 0 | 30 | 0.096 | 0.558 | 0.573 |
| selenoid-original | 3 | 90 | 0 | 30 | 0.099 | 0.557 | 0.580 |
| selenoid-original | 4 | 120 | 0 | 30 | 0.097 | 0.558 | 0.579 |
| selenoid-original | 5 | 150 | 0 | 30 | 0.100 | 0.560 | 0.578 |
| selenoid-original-religada | 1 | 30 | 0 | 30 | 0.100 | 0.558 | 0.572 |
| selenoid-original-religada | 2 | 60 | 0 | 30 | 0.099 | 0.559 | 0.572 |
| selenoid-original-religada | 3 | 90 | 0 | 30 | 0.099 | 0.559 | 0.576 |
| selenoid-original-religada | 4 | 120 | 0 | 30 | 0.100 | 0.562 | 0.577 |
| selenoid-original-religada | 5 | 150 | 0 | 30 | 0.096 | 0.564 | 0.609 |

### PSS por tipo de processo e serviço em n = 1 (MiB; mediana na janela; primeira rodada quente íntegra de cada grade)

| Tipo | Família (figura) | selenoid-ng | selenoid-ng-e68c68d | selenoid-original | selenoid-original-religada |
|---|---|---|---|---|---|
| chrome | navegador: processo principal | 120 | 132 | 135 | 133 |
| renderer | navegador: renderizador | 132 | 132 | 86 | 87 |
| Xvfb | tela, VNC e serviços da imagem | 35 | 79 | 68 | 67 |
| podman.service | orquestrador e podman | 8 | 74 | 12 | 12 |
| utility | navegador: utilitários e zygote | 54 | 54 | 45 | 44 |
| gpu-process | navegador: GPU | 33 | 33 | 43 | 40 |
| zygote | navegador: utilitários e zygote | 41 | 41 | 31 | 30 |
| selenoid-ui-upstream.service | orquestrador e podman | – | – | 21 | 22 |
| selenoid-grid.service | orquestrador e podman | 20 | 21 | – | – |
| selenoid-upstream.service | orquestrador e podman | – | – | 16 | 16 |
| chromedriver | tela, VNC e serviços da imagem | 15 | 15 | 12 | 12 |
| selenoid-ui.service | orquestrador e podman | 13 | 11 | – | – |
| xseld | tela, VNC e serviços da imagem | 11 | 11 | 7 | 7 |
| devtools | tela, VNC e serviços da imagem | 7 | 9 | 8 | 8 |
| fileserver | tela, VNC e serviços da imagem | 7 | 9 | 7 | 7 |
| fluxbox | tela, VNC e serviços da imagem | 7 | 7 | 7 | 7 |
| pulseaudio | tela, VNC e serviços da imagem | – | – | 7 | 7 |
| chrome_crashpad | navegador: utilitários e zygote | 2 | 2 | 2 | 2 |
| entrypoint.sh | tela, VNC e serviços da imagem | 2 | 1 | 1 | 1 |
| conmon | orquestrador e podman | 1 | 1 | 1 | 1 |
| **total** | | **508** | **634** | **510** | **504** |

## Série curta com autenticação Basic na Flotilha (custo do bcrypt por requisição)

| Carga | n | memória A (MiB) | processador grupos (núcleos) | ações ok | latência p50 (s) | p95 (s) |
|---|---|---|---|---|---|---|
| todomvc | 0 | 22 | 0.000 | 0 | nan | nan |
| todomvc | 1 | 290 | 0.094 | 30 | 0.096 | 0.560 |
| todomvc | 2 | 562 | 0.205 | 60 | 0.093 | 0.560 |
| todomvc | 3 | 789 | 0.307 | 90 | 0.096 | 0.558 |
| todomvc | 4 | 1034 | 0.406 | 120 | 0.092 | 0.562 |
| todomvc | 5 | 1294 | 0.531 | 150 | 0.093 | 0.562 |

## Versões superadas (nos CSVs; fora das tabelas acima e das figuras)

- nenhuma

## Séries com swap na VM (no CSV, fora do ajuste e das figuras; refeitas sem swap)

- nenhuma

## Rodadas com falha (no CSV, fora do ajuste e das figuras)

- 2026-11-11/motionmark/selenoid-ng/quente-n3-r3 (2/3 sessões; falha no roteiro)
- 2026-11-11/motionmark/selenoid-ng/quente-n4-r2 (3/4 sessões; falha no roteiro)
- 2026-11-11/motionmark/selenoid-ng/quente-n4-r3 (3/4 sessões; falha no roteiro)
- 2026-11-11/motionmark/selenoid-ng/quente-n5-r2 (4/5 sessões; falha no roteiro)
- 2026-11-11/speedometer/selenoid-ng/quente-n5-r3 (5/5 sessões; falha no roteiro)
