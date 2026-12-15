# 2 × 2 do T3: antes × depois da rede por sessão na VM 750 (gerado por analise.py)

Carga todomvc, cache quente, rotina do 2 × 2 do TCC. Rodadas íntegras: 48 de 48. Inclinação da reta y = a + b·n (custo por sessão), ± = IC 95 %.

## Custo por sessão

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A (MiB) | 248,2 ± 1,5 | 249,0 ± 1,0 | 0,8 ± 1,7 |
| PSS (MiB) | 266,7 ± 18,9 | 267,4 ± 19,0 | 0,6 ± 26,0 |
| memória usada da VM (MiB) | 250,7 ± 2,2 | 250,9 ± 1,7 | 0,1 ± 2,7 |
| shmem dos contêineres (MiB) | 23,3 ± 0,3 | 23,3 ± 0,2 | −0,0 ± 0,4 |
| processador, cpu.stat (núcleos) | 0,0552 ± 0,0020 | 0,0545 ± 0,0022 | −0,0007 ± 0,0029 |
| processador, VM inteira (núcleos) | 0,0650 ± 0,0026 | 0,0660 ± 0,0027 | 0,0010 ± 0,0036 |

## Custo fixo (a da reta)

| | antes | depois |
|---|---|---|
| memória A (MiB) | 91,4 ± 4,4 | 91,2 ± 3,0 |
| processador, cpu.stat (núcleos) | 0,0005 ± 0,0061 | −0,0005 ± 0,0066 |

## Memória A e processador por sessão, por parte da grade

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A: navegador (MiB) | 239,4 ± 1,4 | 240,3 ± 1,0 | 0,8 ± 1,7 |
| memória A: orquestrador (MiB) | −0,1 ± 0,2 | −0,1 ± 0,3 | −0,0 ± 0,3 |
| memória A: podman.service (MiB) | 7,7 ± 0,5 | 7,6 ± 0,6 | −0,2 ± 0,7 |
| memória A: ui (MiB) | 0,0 ± 0,0 | 0,0 ± 0,0 | −0,0 ± 0,1 |
| memória A: conmon (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | 0,0 ± 0,0 |
| processador: navegador (núcleos) | 0,0543 ± 0,0020 | 0,0536 ± 0,0021 | −0,0007 ± 0,0028 |
| processador: orquestrador (núcleos) | 0,0007 ± 0,0001 | 0,0006 ± 0,0000 | −0,0000 ± 0,0001 |
| processador: podman.service (núcleos) | 0,0002 ± 0,0000 | 0,0003 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: ui (núcleos) | −0,0000 ± 0,0000 | −0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: conmon (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Por tipo de processo do contêiner do navegador

| | antes | depois | depois − antes |
|---|---|---|---|
| PSS: renderer (MiB) | 73,9 ± 5,7 | 74,5 ± 5,6 | 0,6 ± 7,7 |
| PSS: chrome (MiB) | 58,6 ± 5,5 | 58,3 ± 5,6 | −0,3 ± 7,7 |
| PSS: Xvfb (MiB) | 32,0 ± 0,3 | 32,0 ± 0,2 | −0,0 ± 0,4 |
| PSS: utility (MiB) | 27,4 ± 2,0 | 27,8 ± 2,0 | 0,4 ± 2,8 |
| PSS: gpu-process (MiB) | 22,0 ± 1,2 | 21,8 ± 1,2 | −0,2 ± 1,6 |
| PSS: zygote (MiB) | 19,7 ± 1,9 | 19,5 ± 1,9 | −0,2 ± 2,6 |
| PSS: xseld (MiB) | 6,3 ± 0,5 | 6,1 ± 0,5 | −0,2 ± 0,7 |
| PSS: chromedriver (MiB) | 4,6 ± 0,9 | 4,6 ± 0,9 | −0,0 ± 1,2 |
| PSS: fileserver (MiB) | 4,2 ± 0,5 | 4,5 ± 0,4 | 0,3 ± 0,6 |
| PSS: devtools (MiB) | 4,3 ± 0,5 | 4,4 ± 0,6 | 0,1 ± 0,7 |
| PSS: fluxbox (MiB) | 3,1 ± 0,4 | 3,1 ± 0,4 | 0,0 ± 0,5 |
| PSS: chrome_crashpad (MiB) | 0,9 ± 0,1 | 1,0 ± 0,1 | 0,0 ± 0,2 |
| PSS: entrypoint.sh (MiB) | 0,6 ± 0,1 | 0,6 ± 0,1 | −0,0 ± 0,1 |
| PSS: cat (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | 0,0 ± 0,0 |
| PSS: tini (MiB) | 0,1 ± 0,0 | 0,1 ± 0,0 | −0,0 ± 0,0 |
| processador: renderer (núcleos) | 0,0241 ± 0,0009 | 0,0238 ± 0,0009 | −0,0004 ± 0,0012 |
| processador: chrome (núcleos) | 0,0139 ± 0,0007 | 0,0137 ± 0,0007 | −0,0002 ± 0,0010 |
| processador: Xvfb (núcleos) | 0,0006 ± 0,0001 | 0,0006 ± 0,0001 | −0,0000 ± 0,0001 |
| processador: utility (núcleos) | 0,0007 ± 0,0001 | 0,0007 ± 0,0001 | 0,0000 ± 0,0002 |
| processador: gpu-process (núcleos) | 0,0058 ± 0,0002 | 0,0058 ± 0,0002 | −0,0000 ± 0,0003 |
| processador: zygote (núcleos) | 0,0001 ± 0,0000 | 0,0001 ± 0,0000 | −0,0000 ± 0,0000 |
| processador: xseld (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chromedriver (núcleos) | 0,0069 ± 0,0003 | 0,0068 ± 0,0003 | −0,0001 ± 0,0004 |
| processador: fileserver (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: devtools (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: fluxbox (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chrome_crashpad (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: entrypoint.sh (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: cat (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: tini (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Ajuste e sanidade

| | antes | depois |
|---|---|---|
| pontos (R² da memória A) | 24 (1,000) | 24 (1,000) |
| idade máxima das sessões no fim da janela (s) | 71,0 | 71,9 |
| criação da sessão, mediana (s) | 1,19 | 1,19 |
| latência das ações, p50 / p95 (s) | 0,054 / 0,539 | 0,051 / 0,538 |

## Rodadas fora do ajuste

- nenhuma

## Referências do TCC (outra VM e outro Chrome: contexto, não comparação direta)

| | memória A por sessão (MiB) | fonte |
|---|---|---|
| campanha 1, Selenoid NG (VM 810, Chrome 155) | 308,5 ± 3,5 | `<experimento>/campanha-1/dados/derivados/ajuste-memoria.csv:26` |
| 2 × 2, NG + imagem do NG (VM 810, Chrome 155) | 309 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:9` |
| 2 × 2, NG + imagem aerokube (VM 810, Chrome 128) | 256 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:10` |
