repetições pareadas: [1, 2, 3]

| Medida | debian156s | alpine156s | alpine156s − debian156s |
|---|---|---|---|
| VM, /proc/stat (núcleos) | 0.0257 ± 0.0075 | 0.0292 ± 0.0049 | 0.0035 ± 0.0124 |
| orquestrador (núcleos na VM) | 0.0002 ± 0.0000 | 0.0002 ± 0.0000 | 0.0000 ± 0.0000 |
| podman (núcleos na VM) | 0.0000 ± 0.0000 | 0.0000 ± 0.0001 | 0.0000 ± 0.0000 |
| rede (núcleos na VM) | 0.0006 ± 0.0001 | 0.0007 ± 0.0001 | 0.0000 ± 0.0001 |
| sessão inteira (núcleo/sessão) | 0.0068 ± 0.0007 | 0.0075 ± 0.0013 | 0.0006 ± 0.0018 |
| soma dos processos (núcleos na VM) | 0.0274 ± 0.0025 | 0.0293 ± 0.0045 | 0.0019 ± 0.0064 |
|   Xvfb | 0.0001 ± 0.0000 | 0.0001 ± 0.0001 | 0.0000 ± 0.0001 |
|   chrome:browser | 0.0010 ± 0.0001 | 0.0009 ± 0.0002 | -0.0000 ± 0.0002 |
|   chrome:gpu-process | 0.0024 ± 0.0003 | 0.0027 ± 0.0005 | 0.0003 ± 0.0007 |
|   chrome:renderer | 0.0029 ± 0.0003 | 0.0033 ± 0.0006 | 0.0004 ± 0.0008 |
|   chrome:utility:network.mojom.NetworkService | 0.0002 ± 0.0001 | 0.0003 ± 0.0000 | 0.0000 ± 0.0000 |
|   chrome:utility:on_device_model.mojom.OnDeviceModelService | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 | -0.0000 ± 0.0000 |
|   chrome:utility:storage.mojom.StorageService | 0.0001 ± 0.0000 | 0.0001 ± 0.0000 | 0.0000 ± 0.0000 |
|   chrome:zygote | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 | -0.0000 ± 0.0000 |
|   tini | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 | -0.0000 ± 0.0000 |
| vida: CPU s/sessão | 5.0 ± 0.2 | 5.6 ± 0.3 | 0.5 ± 0.4 |
| vida: MiB recebidos/sessão | 2.1 ± 0.0 | 2.1 ± 0.0 | 0.0 ± 0.0 |
| vida: pico de memória MiB/sessão | 279.2 ± 185.0 | 243.5 ± 8.5 | -35.7 ± 191.5 |
