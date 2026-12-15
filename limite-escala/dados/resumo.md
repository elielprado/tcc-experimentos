| protocolo | grade | rep | inicio_rapido | n_ok | n_falha | causa | parada | n_max_abertas | n_ritmo | abertas_no_ritmo | previsto_cpu | valida | piloto |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| limite | selenoid-ng | 1 |  | 86 | 87 | abertura |  |  | 82 | 82 | 75.8 | True | False |
| limite | selenoid-original | 1 |  | 195 | 196 | abertura | aberturas_seguidas | 195 | 135 | 135 | 177.6 | True | False |
| limite-rapido | selenoid-ng | 1 | 70 | 88 | 89 | abertura | aberturas_seguidas | 88 | 81 | 81 | 75.8 | True | True |
| limite-rapido | selenoid-ng-16cpus | 1 | 100 | 127 |  |  | atraso | 127 | 106 | 106 | 75.8 | True | True |
| limite | selenium-grid-4-classic | 1 |  | 42 | 43 | abertura | aberturas_seguidas | 42 | 45 | 42 | 64.9 | True | True |
| limite-rapido | selenium-grid-4-classic | 1 | 50 | 0 |  |  |  | 0 |  |  | 64.9 | False | True |
| limite-rapido | selenium-grid-4-dynamic | 1 | 40 | 83 | 84 | abertura | atraso | 84 | 81 | 81 | 60.7 | True | True |
| limite-rapido | selenoid-ng-16cpus-sem-sandbox | 1 | 100 | 130 |  |  | atraso | 130 | 112 | 112 | 75.8 | True | True |
| limite | selenoid-ng | 2 |  | 84 | 85 | abertura | aberturas_seguidas | 84 | 79 | 79 | 75.8 | True | False |
| limite | selenoid-ng | 3 |  | 82 | 83 | abertura | aberturas_seguidas | 85 | 79 | 79 | 75.8 | True | False |
| limite | selenoid-ng-16cpus | 1 |  | 125 |  |  | atraso | 125 | 106 | 106 | 75.8 | True | False |
| limite | selenoid-ng-16cpus-sem-sandbox | 1 |  | 127 |  |  | atraso | 127 | 109 | 109 | 75.8 | True | False |
| limite | selenoid-ng-16cpus-vnc | 1 |  | 127 |  |  | atraso | 127 | 107 | 107 |  | False | False |
| limite | selenoid-ng-16cpus-vnc | 2 |  | 123 |  |  | atraso | 123 | 105 | 105 | 75.8 | True | False |
| limite | selenoid-ng-vnc | 1 |  | 87 | 88 | abertura | aberturas_seguidas | 87 | 82 | 82 | 75.8 | True | False |
| limite | selenoid-ng-vnc | 2 |  | 84 | 85 | abertura | aberturas_seguidas | 85 | 79 | 79 | 75.8 | True | False |
| limite | selenium-grid-4-classic | 1 |  | 42 | 43 | abertura | aberturas_seguidas | 42 | 45 | 42 | 64.9 | True | False |
| limite | selenium-grid-4-classic-sem-vnc | 1 |  | 43 | 44 | abertura | aberturas_seguidas | 43 | 46 | 43 | 64.9 | True | False |
| limite | selenium-grid-4-dynamic-sem-vnc | 1 |  | 88 | 89 | abertura | atraso | 90 | 86 | 86 | 60.7 | True | False |
| limite | selenoid-ng-16cpus-imagem-original-sem-coletor | 1 |  | 150 |  |  | atraso | 150 | 128 | 128 | 75.8 | True | False |
| limite | selenoid-original | 2 |  | 157 |  |  | atraso | 157 | 134 | 134 | 177.6 | True | False |
| limite | selenoid-original-vnc | 1 |  | 151 |  |  | atraso | 151 | 127 | 127 | 177.6 | True | False |
| limite | selenium-grid-4-dynamic | 1 |  | 85 | 86 | abertura | aberturas_seguidas | 85 | 82 | 82 | 60.7 | True | False |
| limite | selenoid-ng-16cpus-imagem-original-sem-coletor | 2 |  | 149 |  |  | atraso | 149 | 127 | 127 | 75.8 | True | False |

`n_ritmo`: último degrau, desde o primeiro da subida, com p99 do atraso < 2 s (a carga acompanha o relógio); `abertas_no_ritmo`: sessões abertas nesse degrau (o limite utilizável do texto); `piloto`: subida com o amostrador dos `parados`, fora das tabelas do texto (decisão de 07/nov).

Subidas sem `meta.json` (interrompidas, ou em andamento quando o comando rodou), ou só com o ambiente: `2026-11-04/limite-rapido/selenoid-ng-sem-sandbox`
