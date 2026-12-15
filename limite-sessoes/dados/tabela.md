# Limite de sessões — gerado por analise/regerar.py

Carga TodoMVC dirigida, VM de 4 vCPU e 4 GiB, limite das grades elevado a 16. Subidas válidas: 12 de 13. Fora da análise por decisão registrada no LOG: 2026-10-23/limite/selenium-grid-4-classic/r2, 2026-10-23/limite/selenium-grid-4-classic/r3, 2026-10-23/limite/selenoid-original/.
Previsto pelas retas da campanha 1 (todomvc, método C, a VM inteira; `ajuste-memoria.csv` ef8bdd79eea8, `ajuste-processador.csv` 573095b70c62). Sustentado: todas as sessões com pelo menos 80% das ações no degrau. "≥ n": chegou ao limite sem falhar.

| Grade | previsto pela memória | previsto pelo processador | previsto (gargalo) | medido: n_ok por subida | sustentado por subida | causas da falha | memória da VM no último degrau que passou (MiB) |
|---|---|---|---|---|---|---|---|
| Flotilha | 10.7 | 18.9 | 10.7 (memória) | 9, 9, 9 | 9, 9, 9 | abertura | 3758 |
| Selenoid original | 13.4 | 44.3 | 13.4 (memória) | 13, 13, 13 | 13, 13, 13 | abertura | 3775 |
| Grid 4 clássico | 12.0 | 16.1 | 12.0 (memória) | 12, 12, 12 | 12, 12, 11 | abertura | 3770 |
| Grid 4 dinâmico | 5.8 | 15.1 | 5.8 (memória) | 5, 5, 6 | 5, 5, 5 | vm_sem_resposta | 3470 |

## Detalhe da falha por subida

- Grid 4 clássico r1: n_ok 12 (sustentado 12), falha em 13 (abertura): ReadTimeoutError: HTTPConnectionPool(host='<lan-39ec>', port=4444): Read timed out. (read timeout=120)
- Grid 4 clássico r4: n_ok 12 (sustentado 12), falha em 13 (abertura): ReadTimeoutError: HTTPConnectionPool(host='<lan-39ec>', port=4444): Read timed out. (read timeout=120)
- Grid 4 clássico r5: n_ok 12 (sustentado 11), falha em 13 (abertura): SessionNotCreatedException: Message: Could not start a new session. Could not start a new session. Error while creating session with the driver service. Stoppin
- Grid 4 dinâmico r1: n_ok 5 (sustentado 5), falha em 6 (vm_sem_resposta): TimeoutExpired: Command '['ssh', '-o', 'BatchMode=yes', '-o', 'ConnectTimeout=8', '-p', '<porta-ssh>', '<usuario>@<lan-39ec>', "podman ps --format '{{.Names}}'"]'
- Grid 4 dinâmico r2: n_ok 0 (sustentado 0), falha em None (None) — INVÁLIDA — registro incompleto: amostrador: 
- Grid 4 dinâmico r3: n_ok 5 (sustentado 5), falha em 6 (vm_sem_resposta) — registro incompleto: amostrador: TimeoutExpired: Command '['ssh', '-o', 'BatchMode=yes', '-o', 'ConnectTimeout=8', '-p', '<porta-ssh>', '<usuario>@<lan-39ec>', "podman ps --format '{{.Names}}'"]'
- Grid 4 dinâmico r4: n_ok 6 (sustentado 5), falha em 7 (vm_sem_resposta) — registro incompleto: amostrador: TimeoutExpired: Command '['ssh', '-o', 'BatchMode=yes', '-o', 'ConnectTimeout=8', '-p', '<porta-ssh>', '<usuario>@<lan-39ec>', "podman ps --format '{{.Names}}'"]'
- Flotilha r1: n_ok 9 (sustentado 9), falha em 10 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Flotilha r2: n_ok 9 (sustentado 9), falha em 10 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Flotilha r3: n_ok 9 (sustentado 9), falha em 10 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Selenoid original r1: n_ok 13 (sustentado 13), falha em 14 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Selenoid original r2: n_ok 13 (sustentado 13), falha em 14 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Selenoid original r3: n_ok 13 (sustentado 13), falha em 14 (abertura): WebDriverException: Message: New session attempts retry count exceeded

