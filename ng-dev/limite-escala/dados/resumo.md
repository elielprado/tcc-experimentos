| data | protocolo | grade | rep | inicio_rapido | n_ok | n_falha | causa | parada | n_max_abertas | n_ritmo | abertas_no_ritmo | previsto_cpu | valida | piloto | interface_aberta |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-12 | limite | selenoid-ng | 1 |  | 122 | 123 | abertura | atraso | 128 | 115 | 115 | 132.1 | True | False | False |
| 2026-11-12 | limite | selenoid-ng | 2 |  | 124 | 125 | abertura | atraso | 128 | 114 | 114 | 132.1 | True | False | False |
| 2026-11-12 | limite | selenoid-ng | 3 |  | 121 | 122 | abertura | atraso | 129 | 113 | 113 | 132.1 | True | False | False |
| 2026-11-12 | limite | selenoid-ng-e68c68d | 1 |  | 89 | 90 | abertura | aberturas_seguidas | 89 | 82 | 82 | 75.1 | True | False | False |
| 2026-11-16 | limite | selenoid-ng-imagem-original | 1 |  | 143 |  |  | atraso | 143 | 121 | 121 | 132.1 | True | False | True |
| 2026-11-16 | limite | selenoid-ng-imagem-original | 2 |  | 141 |  |  | atraso | 141 | 120 | 120 | 132.1 | True | False | True |
| 2026-11-16 | limite | selenoid-ng-vnc | 1 |  | 120 | 121 | abertura | atraso | 128 | 114 | 114 | 132.1 | True | False | True |
| 2026-11-16 | limite | selenoid-ng-vnc | 2 |  | 115 | 116 | abertura | aberturas_seguidas | 116 | 110 | 110 | 132.1 | True | False | True |
| 2026-11-17 | limite | selenoid-ng | 4 |  | 120 | 121 | abertura | atraso | 131 | 115 | 115 | 132.1 | True | False | False |
| 2026-11-17 | limite | selenoid-ng-imagem-original | 3 |  | 147 |  |  | atraso | 147 | 126 | 126 | 132.1 | True | False | False |
| 2026-11-17 | limite | selenoid-ng-imagem-original | 4 |  | 147 |  |  | atraso | 147 | 126 | 126 | 132.1 | True | False | False |
| 2026-11-17 | limite | selenoid-ng-vnc | 3 |  | 131 | 132 | abertura | atraso | 135 | 119 | 119 | 132.1 | True | False | False |
| 2026-11-17 | limite | selenoid-ng-vnc | 4 |  | 126 | 127 | abertura | atraso | 130 | 115 | 115 | 132.1 | True | False | False |
| 2026-11-17 | limite | selenoid-original | 1 |  | 158 |  |  | atraso | 158 | 135 | 135 | 144.1 | True | False | False |
| 2026-11-17 | limite | selenoid-original | 2 |  | 159 |  |  | atraso | 159 | 135 | 135 | 144.1 | True | False | False |
| 2026-11-25 | limite | selenoid-ng-imagem-original | 5 |  | 154 |  |  | atraso | 154 | 132 | 132 | 132.1 | True | False | False |
| 2026-11-25 | limite | selenoid-ng-imagem-original-sem-rede | 1 |  | 157 |  |  | atraso | 157 | 136 | 136 | 132.1 | True | False | False |

`n_ritmo`: último degrau, desde o primeiro da subida, com p99 do atraso < 2 s (a carga acompanha o relógio); `abertas_no_ritmo`: sessões abertas nesse degrau (o limite utilizável do texto); `piloto`: subida com o amostrador dos `parados`, fora das tabelas do texto (decisão de 07/nov); `interface_aberta`: página da interface aberta durante a subida (coletor da Flotilha ligado), fora das comparações (LOG da rodada, 17/nov 14h30).
