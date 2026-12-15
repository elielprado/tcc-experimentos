# F2 do T4: antes × depois na VM 750 (gerado por analise.py)

Carga todomvc, cache quente, rotina do 2 × 2 do TCC. Rodadas íntegras: 48 de 48. Inclinação da reta y = a + b·n (custo por sessão), ± = IC 95 %.

## Custo por sessão

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A (MiB) | 309,4 ± 2,2 | 247,9 ± 1,3 | −61,5 ± 2,5 |
| PSS (MiB) | 298,5 ± 26,5 | 266,6 ± 19,0 | −31,9 ± 31,7 |
| memória usada da VM (MiB) | 309,6 ± 2,8 | 250,2 ± 1,3 | −59,4 ± 3,0 |
| shmem dos contêineres (MiB) | 69,3 ± 0,1 | 23,1 ± 0,3 | −46,3 ± 0,3 |
| processador, cpu.stat (núcleos) | 0,0910 ± 0,0031 | 0,0588 ± 0,0042 | −0,0322 ± 0,0051 |
| processador, VM inteira (núcleos) | 0,1151 ± 0,0045 | 0,0717 ± 0,0056 | −0,0434 ± 0,0069 |

## Custo fixo (a da reta)

| | antes | depois |
|---|---|---|
| memória A (MiB) | 94,6 ± 6,8 | 82,9 ± 3,9 |
| processador, cpu.stat (núcleos) | −0,0022 ± 0,0095 | −0,0021 ± 0,0127 |

## Memória A e processador por sessão, por parte da grade

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A: navegador (MiB) | 296,6 ± 1,0 | 239,3 ± 1,1 | −57,3 ± 1,4 |
| memória A: orquestrador (MiB) | 0,0 ± 0,2 | −0,1 ± 0,2 | −0,1 ± 0,3 |
| memória A: podman.service (MiB) | 12,3 ± 1,9 | 7,6 ± 0,5 | −4,8 ± 1,9 |
| memória A: ui (MiB) | −0,0 ± 0,0 | −0,0 ± 0,0 | 0,0 ± 0,0 |
| memória A: conmon (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | −0,0 ± 0,0 |
| processador: navegador (núcleos) | 0,0877 ± 0,0030 | 0,0577 ± 0,0041 | −0,0299 ± 0,0050 |
| processador: orquestrador (núcleos) | 0,0009 ± 0,0001 | 0,0008 ± 0,0001 | −0,0001 ± 0,0001 |
| processador: podman.service (núcleos) | 0,0023 ± 0,0003 | 0,0003 ± 0,0000 | −0,0020 ± 0,0003 |
| processador: ui (núcleos) | −0,0000 ± 0,0000 | −0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: conmon (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Por tipo de processo do contêiner do navegador

| | antes | depois | depois − antes |
|---|---|---|---|
| PSS: renderer (MiB) | 74,5 ± 5,7 | 75,2 ± 5,4 | 0,7 ± 7,6 |
| PSS: chrome (MiB) | 68,7 ± 6,0 | 58,4 ± 5,7 | −10,3 ± 8,1 |
| PSS: Xvfb (MiB) | 45,8 ± 3,0 | 32,1 ± 0,3 | −13,7 ± 3,0 |
| PSS: utility (MiB) | 27,9 ± 2,0 | 27,2 ± 2,1 | −0,7 ± 2,8 |
| PSS: gpu-process (MiB) | 21,8 ± 1,1 | 21,9 ± 1,2 | 0,1 ± 1,5 |
| PSS: zygote (MiB) | 19,7 ± 1,8 | 19,5 ± 1,9 | −0,1 ± 2,5 |
| PSS: xseld (MiB) | 6,2 ± 0,5 | 6,0 ± 0,5 | −0,2 ± 0,7 |
| PSS: chromedriver (MiB) | 4,7 ± 0,9 | 4,6 ± 0,9 | −0,0 ± 1,2 |
| PSS: devtools (MiB) | 4,4 ± 0,5 | 4,5 ± 0,5 | 0,0 ± 0,7 |
| PSS: fileserver (MiB) | 4,1 ± 0,4 | 4,0 ± 0,5 | −0,0 ± 0,7 |
| PSS: fluxbox (MiB) | 3,0 ± 0,3 | 3,1 ± 0,4 | 0,1 ± 0,5 |
| PSS: chrome_crashpad (MiB) | 0,9 ± 0,1 | 0,9 ± 0,1 | −0,0 ± 0,2 |
| PSS: entrypoint.sh (MiB) | 0,5 ± 0,1 | 0,6 ± 0,1 | 0,0 ± 0,1 |
| PSS: cat (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | 0,0 ± 0,0 |
| PSS: tini (MiB) | 0,1 ± 0,0 | 0,1 ± 0,0 | 0,0 ± 0,0 |
| processador: renderer (núcleos) | 0,0244 ± 0,0011 | 0,0261 ± 0,0018 | 0,0017 ± 0,0021 |
| processador: chrome (núcleos) | 0,0275 ± 0,0012 | 0,0155 ± 0,0013 | −0,0120 ± 0,0017 |
| processador: Xvfb (núcleos) | 0,0006 ± 0,0001 | 0,0007 ± 0,0001 | 0,0001 ± 0,0001 |
| processador: utility (núcleos) | 0,0115 ± 0,0004 | 0,0007 ± 0,0001 | −0,0108 ± 0,0004 |
| processador: gpu-process (núcleos) | 0,0058 ± 0,0003 | 0,0061 ± 0,0004 | 0,0003 ± 0,0005 |
| processador: zygote (núcleos) | 0,0004 ± 0,0000 | 0,0001 ± 0,0000 | −0,0003 ± 0,0000 |
| processador: xseld (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chromedriver (núcleos) | 0,0072 ± 0,0004 | 0,0079 ± 0,0005 | 0,0007 ± 0,0007 |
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
| pontos (R² da memória A) | 24 (1,000) | 24 (1,000) |
| idade máxima das sessões no fim da janela (s) | 66,9 | 67,3 |
| criação da sessão, mediana (s) | 1,18 | 1,21 |
| latência das ações, p50 / p95 (s) | 0,062 / 0,545 | 0,064 / 0,545 |

## Rodadas fora do ajuste

- nenhuma

## Referências do TCC (outra VM e outro Chrome: contexto, não comparação direta)

| | memória A por sessão (MiB) | fonte |
|---|---|---|
| campanha 1, Selenoid NG (VM 810, Chrome 155) | 308,5 ± 3,5 | `<experimento>/campanha-1/dados/derivados/ajuste-memoria.csv:26` |
| 2 × 2, NG + imagem do NG (VM 810, Chrome 155) | 309 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:9` |
| 2 × 2, NG + imagem aerokube (VM 810, Chrome 128) | 256 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:10` |
