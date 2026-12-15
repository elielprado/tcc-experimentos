repetições pareadas: [1, 2, 3]

| Medida | antes | depois | depois − antes |
|---|---|---|---|
| VM, /proc/stat (núcleos) | 0.0594 ± 0.0083 | 0.0249 ± 0.0044 | -0.0344 ± 0.0039 |
| orquestrador (núcleos na VM) | 0.0010 ± 0.0001 | 0.0004 ± 0.0001 | -0.0007 ± 0.0001 |
| podman (núcleos na VM) | 0.0079 ± 0.0006 | 0.0000 ± 0.0001 | -0.0078 ± 0.0006 |
| rede (núcleos na VM) | 0.0028 ± 0.0000 | 0.0007 ± 0.0001 | -0.0022 ± 0.0001 |
| sessão inteira (núcleo/sessão) | 0.0102 ± 0.0007 | 0.0063 ± 0.0008 | -0.0039 ± 0.0003 |
| soma dos processos (núcleos na VM) | 0.0492 ± 0.0026 | 0.0264 ± 0.0029 | -0.0228 ± 0.0017 |
|   Xvfb | 0.0001 ± 0.0000 | 0.0001 ± 0.0001 | 0.0000 ± 0.0001 |
|   chrome:browser | 0.0043 ± 0.0001 | 0.0010 ± 0.0001 | -0.0033 ± 0.0001 |
|   chrome:gpu-process | 0.0021 ± 0.0002 | 0.0022 ± 0.0003 | 0.0001 ± 0.0003 |
|   chrome:renderer | 0.0024 ± 0.0002 | 0.0026 ± 0.0004 | 0.0002 ± 0.0002 |
|   chrome:utility:network.mojom.NetworkService | 0.0009 ± 0.0001 | 0.0002 ± 0.0001 | -0.0007 ± 0.0001 |
|   chrome:utility:on_device_model.mojom.OnDeviceModelService | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 |
|   chrome:utility:storage.mojom.StorageService | 0.0000 ± 0.0000 | 0.0001 ± 0.0000 | 0.0000 ± 0.0000 |
|   chrome:utility:unzip.mojom.Unzipper | 0.0001 ± 0.0003 | 0.0000 ± 0.0000 | -0.0001 ± 0.0003 |
|   chrome:zygote | 0.0001 ± 0.0000 | 0.0000 ± 0.0000 | -0.0001 ± 0.0000 |
|   chromedriver | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 |
|   tini | 0.0001 ± 0.0000 | 0.0001 ± 0.0000 | 0.0000 ± 0.0000 |
| vida: CPU s/sessão | 8.2 ± 0.6 | 4.2 ± 0.6 | -4.0 ± 0.7 |
| vida: MiB recebidos/sessão | 55.9 ± 0.1 | 2.3 ± 0.0 | -53.6 ± 0.1 |
| vida: pico de memória MiB/sessão | 393.3 ± 2.3 | 240.3 ± 2.7 | -153.0 ± 4.9 |
