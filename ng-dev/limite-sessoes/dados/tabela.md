# Limite de sessões — gerado por analise/regerar.py

Carga TodoMVC dirigida, VM de 4 vCPU e 4 GiB, limite das grades elevado a 16. Subidas válidas: 4 de 4.
Previsto pelas retas da campanha 1 (todomvc, método C, a VM inteira; `ajuste-memoria.csv` c4c9ff703367, `ajuste-processador.csv` 38c54ffcc425). Sustentado: todas as sessões com pelo menos 80% das ações no degrau. "≥ n": chegou ao limite sem falhar.

| Grade | previsto pela memória | previsto pelo processador | previsto (gargalo) | medido: n_ok por subida | sustentado por subida | causas da falha | memória da VM no último degrau que passou (MiB) |
|---|---|---|---|---|---|---|---|
| Flotilha | 13.3 | 32.9 | 13.3 (memória) | 12, 12, 12 | 12, 11, 11 | abertura | 3809 |
| Flotilha, versão das campanhas | 10.8 | 18.7 | 10.8 (memória) | 8 | 8 | abertura | 3579 |

## Detalhe da falha por subida

- Flotilha r1: n_ok 12 (sustentado 12), falha em 13 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Flotilha r2: n_ok 12 (sustentado 11), falha em 13 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Flotilha r3: n_ok 12 (sustentado 11), falha em 13 (abertura): WebDriverException: Message: New session attempts retry count exceeded

- Flotilha, versão das campanhas r1: n_ok 8 (sustentado 8), falha em 9 (abertura): WebDriverException: Message: New session attempts retry count exceeded

