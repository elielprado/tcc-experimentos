# 2 × 2 do T3: antes × depois da rede por sessão na VM 810 do TCC (gerado por analise.py)

Carga todomvc, cache quente, rotina do 2 × 2 do TCC. Rodadas íntegras: 48 de 48. Inclinação da reta y = a + b·n (custo por sessão), ± = IC 95 %.

## Custo por sessão

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A (MiB) | 249,5 ± 2,5 | 250,0 ± 2,3 | 0,5 ± 3,3 |
| PSS (MiB) | 265,8 ± 19,0 | 266,4 ± 18,7 | 0,6 ± 25,9 |
| memória usada da VM (MiB) | 253,2 ± 3,2 | 254,2 ± 2,4 | 1,0 ± 3,9 |
| shmem dos contêineres (MiB) | 23,1 ± 0,2 | 23,2 ± 0,1 | 0,1 ± 0,2 |
| processador, cpu.stat (núcleos) | 0,0964 ± 0,0029 | 0,0972 ± 0,0030 | 0,0008 ± 0,0041 |
| processador, VM inteira (núcleos) | 0,1181 ± 0,0040 | 0,1186 ± 0,0040 | 0,0006 ± 0,0055 |

## Custo fixo (a da reta)

| | antes | depois |
|---|---|---|
| memória A (MiB) | 52,0 ± 7,7 | 52,0 ± 7,0 |
| processador, cpu.stat (núcleos) | −0,0104 ± 0,0087 | −0,0139 ± 0,0092 |

## Memória A e processador por sessão, por parte da grade

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A: navegador (MiB) | 235,9 ± 1,3 | 236,9 ± 0,8 | 0,9 ± 1,5 |
| memória A: orquestrador (MiB) | 0,1 ± 0,4 | 0,1 ± 0,2 | −0,0 ± 0,4 |
| memória A: podman.service (MiB) | 11,1 ± 2,1 | 10,8 ± 2,2 | −0,3 ± 3,0 |
| memória A: ui (MiB) | −0,0 ± 0,2 | 0,1 ± 0,2 | 0,1 ± 0,3 |
| memória A: conmon (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | 0,0 ± 0,0 |
| processador: navegador (núcleos) | 0,0950 ± 0,0029 | 0,0958 ± 0,0031 | 0,0008 ± 0,0041 |
| processador: orquestrador (núcleos) | 0,0010 ± 0,0000 | 0,0010 ± 0,0000 | −0,0000 ± 0,0000 |
| processador: podman.service (núcleos) | 0,0004 ± 0,0000 | 0,0004 ± 0,0000 | −0,0000 ± 0,0000 |
| processador: ui (núcleos) | 0,0000 ± 0,0000 | −0,0000 ± 0,0000 | −0,0000 ± 0,0000 |
| processador: conmon (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Por tipo de processo do contêiner do navegador

| | antes | depois | depois − antes |
|---|---|---|---|
| PSS: renderer (MiB) | 72,5 ± 5,5 | 72,7 ± 5,4 | 0,2 ± 7,5 |
| PSS: chrome (MiB) | 57,3 ± 5,6 | 56,9 ± 5,6 | −0,4 ± 7,7 |
| PSS: Xvfb (MiB) | 32,0 ± 0,3 | 32,0 ± 0,3 | −0,0 ± 0,4 |
| PSS: utility (MiB) | 27,8 ± 2,2 | 27,9 ± 2,2 | 0,1 ± 3,0 |
| PSS: gpu-process (MiB) | 21,1 ± 1,1 | 21,3 ± 1,0 | 0,2 ± 1,5 |
| PSS: zygote (MiB) | 19,3 ± 2,0 | 19,5 ± 1,9 | 0,1 ± 2,6 |
| PSS: xseld (MiB) | 6,2 ± 0,5 | 6,2 ± 0,5 | −0,0 ± 0,7 |
| PSS: chromedriver (MiB) | 4,6 ± 0,9 | 4,6 ± 0,9 | 0,0 ± 1,2 |
| PSS: devtools (MiB) | 4,2 ± 0,5 | 4,6 ± 0,5 | 0,4 ± 0,7 |
| PSS: fileserver (MiB) | 4,3 ± 0,5 | 4,4 ± 0,5 | 0,1 ± 0,7 |
| PSS: fluxbox (MiB) | 3,1 ± 0,4 | 3,1 ± 0,4 | −0,0 ± 0,5 |
| PSS: chrome_crashpad (MiB) | 0,9 ± 0,1 | 0,9 ± 0,1 | −0,0 ± 0,2 |
| PSS: entrypoint.sh (MiB) | 0,6 ± 0,1 | 0,6 ± 0,1 | 0,0 ± 0,1 |
| PSS: cat (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | −0,0 ± 0,0 |
| PSS: tini (MiB) | 0,1 ± 0,0 | 0,1 ± 0,0 | 0,0 ± 0,0 |
| processador: renderer (núcleos) | 0,0361 ± 0,0010 | 0,0365 ± 0,0003 | 0,0004 ± 0,0010 |
| processador: chrome (núcleos) | 0,0322 ± 0,0017 | 0,0322 ± 0,0019 | 0,0000 ± 0,0025 |
| processador: Xvfb (núcleos) | 0,0008 ± 0,0001 | 0,0008 ± 0,0000 | 0,0000 ± 0,0001 |
| processador: utility (núcleos) | 0,0048 ± 0,0008 | 0,0049 ± 0,0008 | 0,0001 ± 0,0011 |
| processador: gpu-process (núcleos) | 0,0080 ± 0,0003 | 0,0082 ± 0,0001 | 0,0002 ± 0,0003 |
| processador: zygote (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: xseld (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chromedriver (núcleos) | 0,0117 ± 0,0001 | 0,0117 ± 0,0001 | 0,0000 ± 0,0001 |
| processador: devtools (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: fileserver (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: fluxbox (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chrome_crashpad (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: entrypoint.sh (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: cat (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: tini (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Ajuste e sanidade

| | antes | depois |
|---|---|---|
| pontos (R² da memória A) | 24 (0,999) | 24 (1,000) |
| idade máxima das sessões no fim da janela (s) | 67,2 | 67,1 |
| criação da sessão, mediana (s) | 1,46 | 1,42 |
| latência das ações, p50 / p95 (s) | 0,092 / 0,561 | 0,092 / 0,560 |

## Rodadas fora do ajuste

- nenhuma

## Referências do TCC (outra VM e outro Chrome: contexto, não comparação direta)

| | memória A por sessão (MiB) | fonte |
|---|---|---|
| campanha 1, Selenoid NG (VM 810, Chrome 155) | 308,5 ± 3,5 | `<experimento>/campanha-1/dados/derivados/ajuste-memoria.csv:26` |
| 2 × 2, NG + imagem do NG (VM 810, Chrome 155) | 309 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:9` |
| 2 × 2, NG + imagem aerokube (VM 810, Chrome 128) | 256 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:10` |
