# Estimativa da máquina pelo número de sessões

Gerado por `analise/regerar.py`. vCPU = a + b·n; memória (GiB) = a + b·n. Exemplo vazio = acima do limite medido.

| Configuração | Origem | vCPU | R² | Memória (GiB) | R² | Limite | n = 25 | n = 50 | n = 100 |
|---|---|---|---|---|---|---|---|---|---|
| Flotilha, versão final | subida em 16 vCPU, até 115 | -0.12 + 0.142·n | 0.9989 | 0.65 + 0.304·n | 0.9998 | 115 | 3.4 vCPU; 8.3 GiB | 7.0 vCPU; 15.9 GiB | 14.1 vCPU; 31.1 GiB |
| Selenoid original | subida em 16 vCPU, até 135 | 0.05 + 0.120·n | 0.9993 | 0.61 + 0.293·n | 0.9999 | 135 | 3.0 vCPU; 7.9 GiB | 6.0 vCPU; 15.2 GiB | 12.0 vCPU; 29.9 GiB |
| Selenium Grid 4, dinâmico | subida em 16 vCPU, até 86 | 1.16 + 0.170·n | 0.9993 | 0.87 + 0.605·n | 0.9997 | 86 | 5.4 vCPU; 16.0 GiB | 9.6 vCPU; 31.1 GiB |  |
| Selenium Grid 4, clássico | subida em 16 vCPU, até 43 | 0.76 + 0.168·n | 0.9942 | 1.58 + 0.269·n | 0.9998 | 43 | 5.0 vCPU; 8.3 GiB |  |  |
