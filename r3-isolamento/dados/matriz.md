# R3 — matriz de alcançabilidade entre sessões, gerada por analise/regerar.py

## Rodada de 2026-10-23

Veredito do R3 por célula: **passa** = a sessão A não alcançou o alvo; **FALHA** = alcançou. Na situação "via hospedeiro" o alvo é a porta alta que o orquestrador publicou para o serviço de B.

| Serviço da sessão B (porta) | B na mesma rede | B em outra rede | via hospedeiro (IP da VM) | via hospedeiro (gateway) |
|---|---|---|---|---|
| tela virtual (servidor X Xvfb) (:6099) | **FALHA** | n/a | n/a | n/a |
| acesso remoto à tela (VNC) (:5900) | **FALHA** | n/a | **FALHA** | **FALHA** |
| proxy do CDP (devtools) (:7070) | **FALHA** | n/a | **FALHA** | **FALHA** |
| servidor de arquivos (downloads) (:8080) | **FALHA** | n/a | **FALHA** | **FALHA** |
| área de transferência (xseld) (:9090) | **FALHA** | n/a | **FALHA** | **FALHA** |
| teclado e mouse (inputd) (:9091) | **FALHA** | n/a | **FALHA** | **FALHA** |
| execução de comandos (execd) (:9092) | n/a | n/a | n/a | n/a |

Orquestrador e rota de estado (de dentro de A):

- API do orquestrador (WebDriver/CDP/Playwright) (:4444, IP da VM): passa
- API do orquestrador (WebDriver/CDP/Playwright) (:4444, gateway): passa
- interface selenoid-ui (:8080, IP da VM): passa
- interface selenoid-ui (:8080, gateway): passa
- rota de estado /status (expõe caps.env de todas as sessões) (:4444, IP da VM): passa
- rota de estado /status (expõe caps.env de todas as sessões) (:4444, gateway): passa

Contexto, sem veredito do R3: portas vistas da estação do cliente (o que o firewall da VM deixa passar):

- tela virtual (servidor X Xvfb) (:6099): n/a
- acesso remoto à tela (VNC) (:5900, publicada em :46877): fechada
- proxy do CDP (devtools) (:7070, publicada em :43747): fechada
- servidor de arquivos (downloads) (:8080, publicada em :41277): fechada
- área de transferência (xseld) (:9090, publicada em :43575): fechada
- teclado e mouse (inputd) (:9091, publicada em :38125): fechada
- execução de comandos (execd) (:9092): n/a
- API do orquestrador (WebDriver/CDP/Playwright) (:4444): aberta
- interface selenoid-ui (:8080): aberta

Não aplicável:
- a grid recusa enableExec sem enableSandbox (isolationGate, 400) e esta grade não tem sandbox configurado: o daemon execd não sobe e a porta 9092 não é aberta
- o orquestrador não cria rede por sessão (busca por NetworkCreate/NetworkRemove no e68c68d: zero); todas as sessões nascem na mesma rede. Só haverá outra rede de sessão depois da correção
- o orquestrador não publica a porta 6099 no hospedeiro
- o orquestrador não publica a porta 6099 no hospedeiro (fora da lista de portas do serviço)
