# 2 × 2 do T3: antes × depois da rede por sessão na VM 810 do TCC (gerado por analise.py)

Carga todomvc, cache quente, rotina do 2 × 2 do TCC. Rodadas íntegras: 48 de 48. Inclinação da reta y = a + b·n (custo por sessão), ± = IC 95 %.

## Custo por sessão

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A (MiB) | 304,0 ± 2,4 | 304,3 ± 2,8 | 0,3 ± 3,5 |
| PSS (MiB) | 286,0 ± 21,7 | 287,7 ± 22,1 | 1,7 ± 30,1 |
| memória usada da VM (MiB) | 307,0 ± 3,6 | 307,4 ± 3,2 | 0,4 ± 4,6 |
| shmem dos contêineres (MiB) | 69,0 ± 0,2 | 68,9 ± 0,2 | −0,0 ± 0,2 |
| processador, cpu.stat (núcleos) | 0,1592 ± 0,0043 | 0,1605 ± 0,0040 | 0,0013 ± 0,0057 |
| processador, VM inteira (núcleos) | 0,2048 ± 0,0053 | 0,2080 ± 0,0054 | 0,0032 ± 0,0074 |

## Custo fixo (a da reta)

| | antes | depois |
|---|---|---|
| memória A (MiB) | 55,9 ± 7,1 | 56,0 ± 8,4 |
| processador, cpu.stat (núcleos) | −0,0201 ± 0,0130 | −0,0186 ± 0,0122 |

## Memória A e processador por sessão, por parte da grade

| | antes | depois | depois − antes |
|---|---|---|---|
| memória A: navegador (MiB) | 292,6 ± 0,8 | 292,8 ± 1,7 | 0,2 ± 1,8 |
| memória A: orquestrador (MiB) | 0,2 ± 0,2 | −0,0 ± 0,2 | −0,2 ± 0,3 |
| memória A: podman.service (MiB) | 11,0 ± 2,2 | 11,3 ± 2,1 | 0,3 ± 3,0 |
| memória A: ui (MiB) | 0,0 ± 0,0 | −0,0 ± 0,0 | −0,0 ± 0,0 |
| memória A: conmon (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | 0,0 ± 0,0 |
| processador: navegador (núcleos) | 0,1577 ± 0,0043 | 0,1589 ± 0,0040 | 0,0012 ± 0,0057 |
| processador: orquestrador (núcleos) | 0,0011 ± 0,0000 | 0,0011 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: podman.service (núcleos) | 0,0004 ± 0,0000 | 0,0004 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: ui (núcleos) | −0,0000 ± 0,0000 | −0,0000 ± 0,0000 | −0,0000 ± 0,0000 |
| processador: conmon (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |

## Por tipo de processo do contêiner do navegador

| | antes | depois | depois − antes |
|---|---|---|---|
| PSS: renderer (MiB) | 73,0 ± 5,4 | 73,2 ± 5,4 | 0,3 ± 7,4 |
| PSS: chrome (MiB) | 67,2 ± 5,6 | 67,0 ± 5,8 | −0,2 ± 7,9 |
| PSS: Xvfb (MiB) | 45,6 ± 3,0 | 45,8 ± 3,0 | 0,2 ± 4,1 |
| PSS: utility (MiB) | 28,4 ± 2,3 | 28,4 ± 2,2 | −0,0 ± 3,1 |
| PSS: gpu-process (MiB) | 21,1 ± 1,0 | 21,2 ± 1,0 | 0,1 ± 1,4 |
| PSS: zygote (MiB) | 19,6 ± 1,9 | 19,5 ± 1,9 | −0,1 ± 2,6 |
| PSS: xseld (MiB) | 6,3 ± 0,4 | 6,0 ± 0,7 | −0,4 ± 0,8 |
| PSS: chromedriver (MiB) | 4,6 ± 0,9 | 4,6 ± 0,9 | 0,0 ± 1,2 |
| PSS: devtools (MiB) | 4,1 ± 0,6 | 4,4 ± 0,5 | 0,3 ± 0,8 |
| PSS: fileserver (MiB) | 4,1 ± 0,5 | 4,2 ± 0,6 | 0,1 ± 0,8 |
| PSS: fluxbox (MiB) | 3,0 ± 0,3 | 3,0 ± 0,3 | −0,0 ± 0,5 |
| PSS: chrome_crashpad (MiB) | 0,9 ± 0,1 | 0,9 ± 0,1 | 0,0 ± 0,2 |
| PSS: entrypoint.sh (MiB) | 0,5 ± 0,1 | 0,5 ± 0,1 | 0,0 ± 0,1 |
| PSS: cat (MiB) | 0,3 ± 0,0 | 0,3 ± 0,0 | −0,0 ± 0,0 |
| PSS: tini (MiB) | 0,1 ± 0,0 | 0,1 ± 0,0 | −0,0 ± 0,0 |
| processador: renderer (núcleos) | 0,0375 ± 0,0004 | 0,0373 ± 0,0003 | −0,0002 ± 0,0005 |
| processador: chrome (núcleos) | 0,0505 ± 0,0018 | 0,0509 ± 0,0017 | 0,0004 ± 0,0024 |
| processador: Xvfb (núcleos) | 0,0008 ± 0,0000 | 0,0008 ± 0,0000 | 0,0000 ± 0,0001 |
| processador: utility (núcleos) | 0,0301 ± 0,0007 | 0,0315 ± 0,0010 | 0,0015 ± 0,0012 |
| processador: gpu-process (núcleos) | 0,0084 ± 0,0001 | 0,0084 ± 0,0001 | −0,0000 ± 0,0001 |
| processador: zygote (núcleos) | 0,0005 ± 0,0001 | 0,0005 ± 0,0001 | 0,0000 ± 0,0001 |
| processador: xseld (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chromedriver (núcleos) | 0,0118 ± 0,0001 | 0,0118 ± 0,0001 | −0,0000 ± 0,0001 |
| processador: devtools (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: fileserver (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: fluxbox (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: chrome_crashpad (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: entrypoint.sh (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: cat (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 |
| processador: tini (núcleos) | 0,0000 ± 0,0000 | 0,0000 ± 0,0000 | −0,0000 ± 0,0000 |

## Ajuste e sanidade

| | antes | depois |
|---|---|---|
| pontos (R² da memória A) | 24 (1,000) | 24 (1,000) |
| idade máxima das sessões no fim da janela (s) | 67,4 | 67,2 |
| criação da sessão, mediana (s) | 1,42 | 1,41 |
| latência das ações, p50 / p95 (s) | 0,097 / 0,565 | 0,098 / 0,565 |

## Rodadas fora do ajuste

- nenhuma

## Referências do TCC (outra VM e outro Chrome: contexto, não comparação direta)

| | memória A por sessão (MiB) | fonte |
|---|---|---|
| campanha 1, Selenoid NG (VM 810, Chrome 155) | 308,5 ± 3,5 | `<experimento>/campanha-1/dados/derivados/ajuste-memoria.csv:26` |
| 2 × 2, NG + imagem do NG (VM 810, Chrome 155) | 309 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:9` |
| 2 × 2, NG + imagem aerokube (VM 810, Chrome 128) | 256 ± 4 | `<experimento>/compat-2x2/dados/derivados/tabela.md:10` |
