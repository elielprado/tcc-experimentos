# Campanha 1: rodada ng-dev × outubro

Gerado por `ng-dev/campanha-1/analise/comparar.py` a partir de `ng-dev/campanha-1/dados/derivados/` e de `campanha-1/dados/derivados/`. Inclinação em MiB por sessão (memória) ou núcleos por sessão (processador); ± é o IC 95%.

## Controle (critério do README)

### `selenoid-ng-e68c68d` × `selenoid-ng` de outubro

| n | grandeza | aqui (média de k) | outubro (média ± DP, k) | dentro de ± 2 DP |
|---|---|---|---|---|
| 0 | memória A (MiB) | 19.500 (2) | 17.000 ± 0.000 (5) | não (n = 0, não conta) |
| 0 | memória C (MiB) | 520.400 (2) | 538.360 ± 7.924 (5) | não (n = 0, não conta) |
| 0 | processador, grupos (núcleos) | 0.000 (2) | 0.000 ± 0.000 (5) | sim (n = 0, não conta) |
| 0 | processador, VM (núcleos) | 0.025 (2) | 0.025 ± 0.001 (5) | sim (n = 0, não conta) |
| 1 | memória A (MiB) | 376.450 (2) | 368.680 ± 7.021 (5) | sim |
| 1 | memória C (MiB) | 883.950 (2) | 883.600 ± 9.779 (5) | sim |
| 1 | processador, grupos (núcleos) | 0.149 (2) | 0.148 ± 0.003 (5) | sim |
| 1 | processador, VM (núcleos) | 0.218 (2) | 0.215 ± 0.004 (5) | sim |
| 2 | memória A (MiB) | 674.700 (2) | 666.840 ± 5.180 (5) | sim |
| 2 | memória C (MiB) | 1181.750 (2) | 1182.000 ± 12.684 (5) | sim |
| 2 | processador, grupos (núcleos) | 0.319 (2) | 0.316 ± 0.007 (5) | sim |
| 2 | processador, VM (núcleos) | 0.433 (2) | 0.428 ± 0.007 (5) | sim |
| 3 | memória A (MiB) | 971.700 (2) | 972.240 ± 7.507 (5) | sim |
| 3 | memória C (MiB) | 1480.800 (2) | 1494.780 ± 9.016 (5) | sim |
| 3 | processador, grupos (núcleos) | 0.481 (2) | 0.481 ± 0.008 (5) | sim |
| 3 | processador, VM (núcleos) | 0.637 (2) | 0.634 ± 0.012 (5) | sim |
| 4 | memória A (MiB) | 1281.200 (2) | 1276.560 ± 7.276 (5) | sim |
| 4 | memória C (MiB) | 1779.200 (2) | 1800.520 ± 14.173 (5) | sim |
| 4 | processador, grupos (núcleos) | 0.654 (2) | 0.653 ± 0.014 (5) | sim |
| 4 | processador, VM (núcleos) | 0.859 (2) | 0.857 ± 0.017 (5) | sim |
| 5 | memória A (MiB) | 1572.350 (2) | 1570.760 ± 7.904 (5) | sim |
| 5 | memória C (MiB) | 2071.850 (2) | 2089.280 ± 7.131 (5) | **não** |
| 5 | processador, grupos (núcleos) | 0.837 (2) | 0.832 ± 0.026 (5) | sim |
| 5 | processador, VM (núcleos) | 1.092 (2) | 1.075 ± 0.033 (5) | sim |

| reta | aqui (IC 95%) | outubro (IC 95%) | diferença < soma dos IC |
|---|---|---|---|
| m (MiB/sessão), cgroup | 307.867 ± 6.741 | 308.510 ± 3.481 | sim |
| c (núcleos/sessão), cgroup | 0.167 ± 0.004 | 0.167 ± 0.003 | sim |
| m (MiB/sessão), vm | 306.922 ± 8.243 | 309.093 ± 3.631 | sim |
| c (núcleos/sessão), vm | 0.213 ± 0.005 | 0.211 ± 0.004 | sim |

**Resultado:** falha em n 5, memória C (MiB).

### `selenoid-original` × `selenoid-original` de outubro

| n | grandeza | aqui (média de k) | outubro (média ± DP, k) | dentro de ± 2 DP |
|---|---|---|---|---|
| 0 | memória A (MiB) | 25.000 (2) | 28.900 ± 0.000 (5) | não (n = 0, não conta) |
| 0 | memória C (MiB) | 400.050 (2) | 379.960 ± 5.416 (5) | não (n = 0, não conta) |
| 0 | processador, grupos (núcleos) | 0.001 (2) | 0.001 ± 0.000 (5) | não (n = 0, não conta) |
| 0 | processador, VM (núcleos) | 0.018 (2) | 0.019 ± 0.001 (5) | sim (n = 0, não conta) |
| 1 | memória A (MiB) | 300.400 (2) | 303.740 ± 2.155 (5) | sim |
| 1 | memória C (MiB) | 677.600 (2) | 654.500 ± 2.688 (5) | **não** |
| 1 | processador, grupos (núcleos) | 0.075 (2) | 0.074 ± 0.001 (5) | **não** |
| 1 | processador, VM (núcleos) | 0.106 (2) | 0.105 ± 0.002 (5) | sim |
| 2 | memória A (MiB) | 551.950 (2) | 554.500 ± 3.099 (5) | sim |
| 2 | memória C (MiB) | 935.800 (2) | 906.700 ± 5.772 (5) | **não** |
| 2 | processador, grupos (núcleos) | 0.172 (2) | 0.151 ± 0.002 (5) | **não** |
| 2 | processador, VM (núcleos) | 0.223 (2) | 0.195 ± 0.003 (5) | **não** |
| 3 | memória A (MiB) | 800.500 (2) | 801.560 ± 4.133 (5) | sim |
| 3 | memória C (MiB) | 1200.600 (2) | 1170.760 ± 3.821 (5) | **não** |
| 3 | processador, grupos (núcleos) | 0.266 (2) | 0.227 ± 0.003 (5) | **não** |
| 3 | processador, VM (núcleos) | 0.334 (2) | 0.284 ± 0.004 (5) | **não** |
| 4 | memória A (MiB) | 1049.850 (2) | 1052.440 ± 7.897 (5) | sim |
| 4 | memória C (MiB) | 1445.900 (2) | 1422.740 ± 6.578 (5) | **não** |
| 4 | processador, grupos (núcleos) | 0.363 (2) | 0.303 ± 0.003 (5) | **não** |
| 4 | processador, VM (núcleos) | 0.450 (2) | 0.378 ± 0.005 (5) | **não** |
| 5 | memória A (MiB) | 1292.050 (2) | 1299.660 ± 3.052 (5) | **não** |
| 5 | memória C (MiB) | 1687.450 (2) | 1670.900 ± 5.110 (5) | **não** |
| 5 | processador, grupos (núcleos) | 0.456 (2) | 0.383 ± 0.007 (5) | **não** |
| 5 | processador, VM (núcleos) | 0.564 (2) | 0.469 ± 0.014 (5) | **não** |

| reta | aqui (IC 95%) | outubro (IC 95%) | diferença < soma dos IC |
|---|---|---|---|
| m (MiB/sessão), cgroup | 252.354 ± 3.633 | 252.777 ± 1.904 | sim |
| c (núcleos/sessão), cgroup | 0.092 ± 0.002 | 0.076 ± 0.001 | **não** |
| m (MiB/sessão), vm | 257.329 ± 4.768 | 257.814 ± 1.831 | sim |
| c (núcleos/sessão), vm | 0.111 ± 0.003 | 0.090 ± 0.001 | **não** |

**Resultado:** falha em n 1, memória C (MiB); n 1, processador, grupos (núcleos); n 2, memória C (MiB); n 2, processador, grupos (núcleos); n 2, processador, VM (núcleos); n 3, memória C (MiB); n 3, processador, grupos (núcleos); n 3, processador, VM (núcleos); n 4, memória C (MiB); n 4, processador, grupos (núcleos); n 4, processador, VM (núcleos); n 5, memória A (MiB); n 5, memória C (MiB); n 5, processador, grupos (núcleos); n 5, processador, VM (núcleos); c (núcleos/sessão), cgroup; c (núcleos/sessão), vm.

### `selenoid-original-religada` × `selenoid-original` de outubro

| n | grandeza | aqui (média de k) | outubro (média ± DP, k) | dentro de ± 2 DP |
|---|---|---|---|---|
| 0 | memória A (MiB) | 27.000 (2) | 28.900 ± 0.000 (5) | não (n = 0, não conta) |
| 0 | memória C (MiB) | 378.700 (2) | 379.960 ± 5.416 (5) | sim (n = 0, não conta) |
| 0 | processador, grupos (núcleos) | 0.001 (2) | 0.001 ± 0.000 (5) | sim (n = 0, não conta) |
| 0 | processador, VM (núcleos) | 0.020 (2) | 0.019 ± 0.001 (5) | sim (n = 0, não conta) |
| 1 | memória A (MiB) | 301.400 (2) | 303.740 ± 2.155 (5) | sim |
| 1 | memória C (MiB) | 652.350 (2) | 654.500 ± 2.688 (5) | sim |
| 1 | processador, grupos (núcleos) | 0.075 (2) | 0.074 ± 0.001 (5) | **não** |
| 1 | processador, VM (núcleos) | 0.108 (2) | 0.105 ± 0.002 (5) | **não** |
| 2 | memória A (MiB) | 550.250 (2) | 554.500 ± 3.099 (5) | sim |
| 2 | memória C (MiB) | 900.100 (2) | 906.700 ± 5.772 (5) | sim |
| 2 | processador, grupos (núcleos) | 0.175 (2) | 0.151 ± 0.002 (5) | **não** |
| 2 | processador, VM (núcleos) | 0.224 (2) | 0.195 ± 0.003 (5) | **não** |
| 3 | memória A (MiB) | 792.600 (2) | 801.560 ± 4.133 (5) | **não** |
| 3 | memória C (MiB) | 1145.000 (2) | 1170.760 ± 3.821 (5) | **não** |
| 3 | processador, grupos (núcleos) | 0.270 (2) | 0.227 ± 0.003 (5) | **não** |
| 3 | processador, VM (núcleos) | 0.340 (2) | 0.284 ± 0.004 (5) | **não** |
| 4 | memória A (MiB) | 1050.500 (2) | 1052.440 ± 7.897 (5) | sim |
| 4 | memória C (MiB) | 1424.500 (2) | 1422.740 ± 6.578 (5) | sim |
| 4 | processador, grupos (núcleos) | 0.368 (2) | 0.303 ± 0.003 (5) | **não** |
| 4 | processador, VM (núcleos) | 0.459 (2) | 0.378 ± 0.005 (5) | **não** |
| 5 | memória A (MiB) | 1301.300 (2) | 1299.660 ± 3.052 (5) | sim |
| 5 | memória C (MiB) | 1666.900 (2) | 1670.900 ± 5.110 (5) | sim |
| 5 | processador, grupos (núcleos) | 0.460 (2) | 0.383 ± 0.007 (5) | **não** |
| 5 | processador, VM (núcleos) | 0.567 (2) | 0.469 ± 0.014 (5) | **não** |

| reta | aqui (IC 95%) | outubro (IC 95%) | diferença < soma dos IC |
|---|---|---|---|
| m (MiB/sessão), cgroup | 253.178 ± 3.272 | 252.777 ± 1.904 | sim |
| c (núcleos/sessão), cgroup | 0.093 ± 0.002 | 0.076 ± 0.001 | **não** |
| m (MiB/sessão), vm | 257.213 ± 3.892 | 257.814 ± 1.831 | sim |
| c (núcleos/sessão), vm | 0.111 ± 0.004 | 0.090 ± 0.001 | **não** |

**Resultado:** falha em n 1, processador, grupos (núcleos); n 1, processador, VM (núcleos); n 2, processador, grupos (núcleos); n 2, processador, VM (núcleos); n 3, memória A (MiB); n 3, memória C (MiB); n 3, processador, grupos (núcleos); n 3, processador, VM (núcleos); n 4, processador, grupos (núcleos); n 4, processador, VM (núcleos); n 5, processador, grupos (núcleos); n 5, processador, VM (núcleos); c (núcleos/sessão), cgroup; c (núcleos/sessão), vm.

## Flotilha da dev (`selenoid-ng` daqui) × Flotilha de outubro

| carga | método | grandeza | intercepto aqui | intercepto outubro | inclinação aqui | inclinação outubro | IC se sobrepõem |
|---|---|---|---|---|---|---|---|
| motionmark | cgroup | processador | -0.021 ± 0.010 | 0.015 ± 0.014 | 0.510 ± 0.004 | 0.522 ± 0.005 | **não** |
| motionmark | cgroup | memória | 27.870 ± 5.673 | 82.447 ± 32.389 | 314.267 ± 2.001 | 316.138 ± 10.839 | sim |
| motionmark | vm | processador | 0.006 ± 0.011 | 0.051 ± 0.022 | 0.530 ± 0.004 | 0.550 ± 0.007 | **não** |
| motionmark | vm | memória | 509.043 ± 6.345 | 600.659 ± 31.661 | 314.619 ± 2.238 | 317.280 ± 10.596 | sim |
| speedometer | cgroup | processador | 0.978 ± 0.530 | 0.885 ± 0.537 | 0.641 ± 0.181 | 0.690 ± 0.191 | sim |
| speedometer | cgroup | memória | 88.410 ± 95.768 | 87.888 ± 82.522 | 646.258 ± 32.617 | 687.116 ± 29.389 | sim |
| speedometer | vm | processador | 0.860 ± 0.428 | 0.794 ± 0.445 | 0.783 ± 0.146 | 0.826 ± 0.159 | sim |
| speedometer | vm | memória | 586.122 ± 97.934 | 615.629 ± 104.486 | 646.492 ± 33.355 | 674.490 ± 37.211 | sim |
| todomvc | cgroup | processador | -0.011 ± 0.008 | -0.012 ± 0.010 | 0.102 ± 0.003 | 0.167 ± 0.003 | **não** |
| todomvc | cgroup | memória | 34.025 ± 7.985 | 40.751 ± 10.540 | 251.846 ± 2.637 | 308.510 ± 3.481 | **não** |
| todomvc | vm | processador | 0.015 ± 0.010 | 0.012 ± 0.012 | 0.121 ± 0.003 | 0.211 ± 0.004 | **não** |
| todomvc | vm | memória | 519.865 ± 8.839 | 558.689 ± 10.994 | 249.996 ± 2.919 | 309.093 ± 3.631 | **não** |

