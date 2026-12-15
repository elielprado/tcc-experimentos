# Memória do contêiner do navegador pela idade da sessão, gerado por analise/regerar.py

Sessão WebDriver parada na TodoMVC, leitura do `memory.stat` do contêiner a cada 2 s pelo `s1_shmem.py`. Em cada marco, a primeira leitura com idade igual ou maior. MiB.

| idade (s) | shmem 2026-11-16 campanhas | shmem 2026-11-16 dev | anon 2026-11-16 campanhas | anon 2026-11-16 dev |
|---|---|---|---|---|
| 10 | 20.9 | 20.7 | 198.8 | 194.0 |
| 15 | 66.6 | 20.7 | 205.7 | 194.0 |
| 20 | 66.7 | 20.7 | 205.7 | 194.1 |
| 30 | 66.6 | 20.7 | 205.2 | 195.6 |
| 45 | 66.7 | 20.7 | 197.5 | 187.0 |
| 60 | 66.7 | 20.8 | 196.6 | 186.3 |
| 70 | 88.4 | 39.7 | 206.2 | 210.2 |
| 75 | 94.2 | 39.7 | 207.3 | 210.1 |
| 90 | 167.1 | 44.0 | 234.5 | 209.4 |
| 120 | 167.2 | 44.0 | 233.9 | 209.4 |
| 180 | 167.3 | 44.2 | 235.9 | 211.8 |
| 300 | 167.3 | 44.2 | 239.9 | 211.4 |
| 600 | 167.3 | 44.2 | 241.2 | 212.0 |

| célula | leituras | idade final (s) | shmem máximo (MiB) | idade do máximo (s) |
|---|---|---|---|---|
| 2026-11-16 campanhas | 283 | 600 | 167.3 | 180 |
| 2026-11-16 dev | 283 | 600 | 44.2 | 180 |
