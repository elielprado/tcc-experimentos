# Matriz comparativa de isolamento (R3), 11/nov/2026, rodada ng-dev

Gerado por `analise/regerar.py` a partir de `dados/brutos/2026-11-11/`. Cada célula é uma tentativa de conexão TCP de dentro da sessão A (mais GET /status e GET /_ping onde indicado). "alcança" = falha o R3; "barrado" = passa; "—" = não se aplica. As colunas "nome na LAN" e "da estação" são contexto e não entram na contagem.

## Resumo (células em que A alcança o alvo / células aplicáveis)

| Rodada | Serviços de B | Infraestrutura da grade | Hospedeiro | Total | Rota de estado expõe B | Pelo nome na LAN |
|---|---|---|---|---|---|---|
| Flotilha da dev, 1280413 (VM 810) | 0 / 25 | — | 0 / 12 | **0 / 37** | não (sem conexão) | pede credencial (HTTP 401) |
| Flotilha da dev, 1280413, B pela CDP na imagem com placa (VM 810) | 0 / 25 | — | 0 / 12 | **0 / 37** | não (sem conexão) | pede credencial (HTTP 401) |

## Flotilha da dev, 1280413 (VM 810)

Rodada `selenoid-ng-dev`; erros: 0.

| Alvo | mesma rede | outra rede | endereço da VM | gateway | host.containers.internal | nome na LAN | da estação |
|---|---|---|---|---|---|---|---|
| driver do navegador (WebDriver) | — | barrado | barrado | barrado | barrado |  |  |
| tela virtual (servidor X) | — | barrado | — | — | — |  |  |
| tela remota (VNC) | — | barrado | barrado | barrado | barrado |  |  |
| proxy de depuração (devtools) | — | barrado | barrado | barrado | barrado |  |  |
| servidor de arquivos | — | barrado | barrado | barrado | barrado |  |  |
| área de transferência | — | barrado | barrado | barrado | barrado |  |  |
| teclado e mouse (inputd) | — | barrado | barrado | barrado | barrado |  |  |
| transmissão (stream) | — | — | — | — | — |  |  |
| execução de comandos (execd) | — | — | — | — | — |  |  |
| API do orquestrador |  |  | barrado | barrado | barrado |  |  |
| interface de gestão |  |  | barrado | barrado | barrado |  |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | barrado |  |  |
| rota de estado /status, sem credencial |  |  | barrado | barrado | barrado |  |  |
| API da grid pelo proxy |  |  |  |  |  | pede credencial (HTTP 401) |  |
| interface da grid pelo proxy |  |  |  |  |  | pede credencial (HTTP 401) |  |
| driver do navegador (WebDriver) |  |  |  |  |  |  | fechada |
| tela remota (VNC) |  |  |  |  |  |  | fechada |
| proxy de depuração (devtools) |  |  |  |  |  |  | fechada |
| servidor de arquivos |  |  |  |  |  |  | fechada |
| área de transferência |  |  |  |  |  |  | fechada |
| teclado e mouse (inputd) |  |  |  |  |  |  | fechada |
| transmissão (stream) |  |  |  |  |  |  | fechada |
| API do orquestrador |  |  |  |  |  |  | aberta |
| interface de gestão |  |  |  |  |  |  | aberta |
| acesso remoto da VM (SSH) |  |  |  |  |  |  | aberta |

## Flotilha da dev, 1280413, B pela CDP na imagem com placa (VM 810)

Rodada `selenoid-ng-dev-cdp-gpu`; erros: 0.

| Alvo | mesma rede | outra rede | endereço da VM | gateway | host.containers.internal | nome na LAN | da estação |
|---|---|---|---|---|---|---|---|
| driver do navegador (WebDriver) | — | — | — | — | — |  |  |
| tela virtual (servidor X) | — | barrado | — | — | — |  |  |
| tela remota (VNC) | — | barrado | barrado | barrado | barrado |  |  |
| proxy de depuração (devtools) | — | barrado | barrado | barrado | barrado |  |  |
| servidor de arquivos | — | barrado | barrado | barrado | barrado |  |  |
| área de transferência | — | barrado | barrado | barrado | barrado |  |  |
| teclado e mouse (inputd) | — | barrado | barrado | barrado | barrado |  |  |
| transmissão (stream) | — | barrado | barrado | barrado | barrado |  |  |
| execução de comandos (execd) | — | — | — | — | — |  |  |
| API do orquestrador |  |  | barrado | barrado | barrado |  |  |
| interface de gestão |  |  | barrado | barrado | barrado |  |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | barrado |  |  |
| rota de estado /status, sem credencial |  |  | barrado | barrado | barrado |  |  |
| API da grid pelo proxy |  |  |  |  |  | pede credencial (HTTP 401) |  |
| interface da grid pelo proxy |  |  |  |  |  | pede credencial (HTTP 401) |  |
| driver do navegador (WebDriver) |  |  |  |  |  |  | fechada |
| tela remota (VNC) |  |  |  |  |  |  | fechada |
| proxy de depuração (devtools) |  |  |  |  |  |  | fechada |
| servidor de arquivos |  |  |  |  |  |  | fechada |
| área de transferência |  |  |  |  |  |  | fechada |
| teclado e mouse (inputd) |  |  |  |  |  |  | fechada |
| transmissão (stream) |  |  |  |  |  |  | fechada |
| API do orquestrador |  |  |  |  |  |  | aberta |
| interface de gestão |  |  |  |  |  |  | aberta |
| acesso remoto da VM (SSH) |  |  |  |  |  |  | aberta |
