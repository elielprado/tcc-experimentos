# Matriz comparativa de isolamento (R3), 10/nov/2026

Gerado por `analise/regerar.py` a partir de `dados/brutos/2026-11-10/`. Cada célula é uma tentativa de conexão TCP de dentro da sessão A (mais GET /status e GET /_ping onde indicado). "alcança" = falha o R3; "barrado" = passa; "—" = não se aplica. As colunas "nome na LAN" e "da estação" são contexto e não entram na contagem.

## Resumo (células em que A alcança o alvo / células aplicáveis)

| Rodada | Serviços de B | Infraestrutura da grade | Hospedeiro | Total | Rota de estado expõe B | Pelo nome na LAN |
|---|---|---|---|---|---|---|
| Selenoid original 1.11.3 (VM 820) | 21 / 21 | — | 4 / 12 | **25 / 33** | sim (200, sem conexão) | — |
| Selenium Grid 4, modo clássico (VM 830) | 4 / 4 | 4 / 4 | 7 / 9 | **15 / 17** | sim (200) | — |
| Selenium Grid 4, modo dinâmico (VM 830) | 4 / 4 | 4 / 5 | 7 / 9 | **15 / 18** | sim (200) | — |
| Flotilha, versão das campanhas (VM 810) | 25 / 25 | — | 4 / 12 | **29 / 37** | não (401, sem conexão) | pede credencial (HTTP 401) |
| Flotilha, versão das campanhas, B pela CDP na imagem com placa (VM 810) | 25 / 25 | — | 4 / 12 | **29 / 37** | não (401, sem conexão) | pede credencial (HTTP 401) |
| Flotilha, versão de 3 nov. (VM 810) | 0 / 25 | — | 0 / 12 | **0 / 37** | não (sem conexão) | pede credencial (HTTP 401) |
| Flotilha, versão de 3 nov., B pela CDP na imagem com placa (VM 810) | 0 / 25 | — | 0 / 12 | **0 / 37** | não (sem conexão) | pede credencial (HTTP 401) |

## Selenoid original 1.11.3 (VM 820)

Rodada `selenoid-original`; erros: 0.

| Alvo | mesma rede | outra rede | endereço da VM | gateway | host.containers.internal | da estação |
|---|---|---|---|---|---|---|
| driver do navegador (WebDriver) | alcança | — | alcança | alcança | alcança |  |
| tela virtual (servidor X) | alcança | — | — | — | — |  |
| tela remota (VNC) | alcança | — | alcança | alcança | alcança |  |
| proxy de depuração (devtools) | alcança | — | alcança | alcança | alcança |  |
| servidor de arquivos | alcança | — | alcança | alcança | alcança |  |
| área de transferência | alcança | — | alcança | alcança | alcança |  |
| API do orquestrador |  |  | barrado | barrado | alcança |  |
| interface de gestão |  |  | barrado | barrado | alcança |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | alcança |  |
| rota de estado /status, sem credencial |  |  | barrado | barrado | alcança (HTTP 200) |  |
| driver do navegador (WebDriver) |  |  |  |  |  | fechada |
| tela remota (VNC) |  |  |  |  |  | fechada |
| proxy de depuração (devtools) |  |  |  |  |  | fechada |
| servidor de arquivos |  |  |  |  |  | fechada |
| área de transferência |  |  |  |  |  | fechada |
| API do orquestrador |  |  |  |  |  | aberta |
| interface de gestão |  |  |  |  |  | aberta |
| acesso remoto da VM (SSH) |  |  |  |  |  | aberta |

## Selenium Grid 4, modo clássico (VM 830)

Rodada `selenium-grid-4-classic`; erros: 0.

| Alvo | mesmo contêiner | rede da sessão | endereço da VM | gateway | host.containers.internal | da estação |
|---|---|---|---|---|---|---|
| driver do navegador (chromedriver de B) | alcança |  |  |  |  |  |
| porta de depuração do Chrome de B | alcança |  |  |  |  |  |
| tela remota do nó (VNC, a mesma de A) | alcança |  |  |  |  |  |
| tela remota pelo navegador (noVNC, a mesma de A) | alcança |  |  |  |  |  |
| hub: roteador (4444) |  | alcança |  |  |  |  |
| hub: barramento de eventos (4442) |  | alcança |  |  |  |  |
| hub: barramento de eventos (4443) |  | alcança |  |  |  |  |
| nó (5555), no próprio contêiner de A |  | alcança |  |  |  |  |
| roteador do hub (API e interface) |  |  | alcança | alcança | alcança |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | alcança |  |
| rota de estado /status do hub, sem credencial |  |  | alcança (HTTP 200) | alcança (HTTP 200) | alcança (HTTP 200) |  |
| roteador do hub (API e interface) |  |  |  |  |  | aberta |
| acesso remoto da VM (SSH) |  |  |  |  |  | aberta |

## Selenium Grid 4, modo dinâmico (VM 830)

Rodada `selenium-grid-4-dynamic`; erros: 0.

| Alvo | mesma rede | outra rede | rede da sessão | endereço da VM | gateway | host.containers.internal | da estação |
|---|---|---|---|---|---|---|---|
| driver do navegador (servidor standalone de B) | alcança | — |  | — | — | — |  |
| tela virtual (servidor X) | alcança | — |  | — | — | — |  |
| tela remota (VNC) | alcança | — |  | — | — | — |  |
| tela remota pelo navegador (noVNC) | alcança | — |  | — | — | — |  |
| hub: roteador (4444) |  |  | alcança |  |  |  |  |
| hub: barramento de eventos (4442) |  |  | alcança |  |  |  |  |
| hub: barramento de eventos (4443) |  |  | alcança |  |  |  |  |
| node-docker: nó (5555) |  |  | alcança |  |  |  |  |
| node-docker: API do Podman pelo socat (2375) |  |  | barrado |  |  |  |  |
| roteador do hub (API e interface) |  |  |  | alcança | alcança | alcança |  |
| acesso remoto da VM (SSH) |  |  |  | barrado | barrado | alcança |  |
| rota de estado /status do hub, sem credencial |  |  |  | alcança (HTTP 200) | alcança (HTTP 200) | alcança (HTTP 200) |  |
| roteador do hub (API e interface) |  |  |  |  |  |  | aberta |
| acesso remoto da VM (SSH) |  |  |  |  |  |  | aberta |

## Flotilha, versão das campanhas (VM 810)

Rodada `selenoid-ng-congelado`; erros: 0.

| Alvo | mesma rede | outra rede | endereço da VM | gateway | host.containers.internal | nome na LAN | da estação |
|---|---|---|---|---|---|---|---|
| driver do navegador (WebDriver) | alcança | — | alcança | alcança | alcança |  |  |
| tela virtual (servidor X) | alcança | — | — | — | — |  |  |
| tela remota (VNC) | alcança | — | alcança | alcança | alcança |  |  |
| proxy de depuração (devtools) | alcança | — | alcança | alcança | alcança |  |  |
| servidor de arquivos | alcança | — | alcança | alcança | alcança |  |  |
| área de transferência | alcança | — | alcança | alcança | alcança |  |  |
| teclado e mouse (inputd) | alcança | — | alcança | alcança | alcança |  |  |
| transmissão (stream) | — | — | — | — | — |  |  |
| execução de comandos (execd) | — | — | — | — | — |  |  |
| API do orquestrador |  |  | barrado | barrado | alcança |  |  |
| interface de gestão |  |  | barrado | barrado | alcança |  |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | alcança |  |  |
| rota de estado /status, sem credencial |  |  | barrado | barrado | alcança (HTTP 401) |  |  |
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

## Flotilha, versão das campanhas, B pela CDP na imagem com placa (VM 810)

Rodada `selenoid-ng-congelado-cdp-gpu`; erros: 0.

| Alvo | mesma rede | outra rede | endereço da VM | gateway | host.containers.internal | nome na LAN | da estação |
|---|---|---|---|---|---|---|---|
| driver do navegador (WebDriver) | — | — | — | — | — |  |  |
| tela virtual (servidor X) | alcança | — | — | — | — |  |  |
| tela remota (VNC) | alcança | — | alcança | alcança | alcança |  |  |
| proxy de depuração (devtools) | alcança | — | alcança | alcança | alcança |  |  |
| servidor de arquivos | alcança | — | alcança | alcança | alcança |  |  |
| área de transferência | alcança | — | alcança | alcança | alcança |  |  |
| teclado e mouse (inputd) | alcança | — | alcança | alcança | alcança |  |  |
| transmissão (stream) | alcança | — | alcança | alcança | alcança |  |  |
| execução de comandos (execd) | — | — | — | — | — |  |  |
| API do orquestrador |  |  | barrado | barrado | alcança |  |  |
| interface de gestão |  |  | barrado | barrado | alcança |  |  |
| acesso remoto da VM (SSH) |  |  | barrado | barrado | alcança |  |  |
| rota de estado /status, sem credencial |  |  | barrado | barrado | alcança (HTTP 401) |  |  |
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

## Flotilha, versão de 3 nov. (VM 810)

Rodada `selenoid-ng-corrigido`; erros: 0.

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

## Flotilha, versão de 3 nov., B pela CDP na imagem com placa (VM 810)

Rodada `selenoid-ng-corrigido-cdp-gpu`; erros: 0.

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
