# Índice dos arquivos

Gerado junto com esta cópia. Em cada CSV, a primeira linha traz os nomes das colunas listados aqui.

## campanha-1

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `campanha-1/dados/ajuste-memoria.csv` | 2883 | 36 | `grade`, `carga`, `metodo`, `M0_mib`, `M0_mib_ic95`, `m_mib_por_sessao`, `m_mib_por_sessao_ic95`, `r2`, `pontos` |
| `campanha-1/dados/ajuste-processador.csv` | 1846 | 24 | `grade`, `carga`, `metodo`, `c0_nucleos`, `c0_nucleos_ic95`, `c_nucleos_por_sessao`, `c_nucleos_por_sessao_ic95`, `r2`, `pontos` |
| `campanha-1/dados/falta-de-ajuste.csv` | 10751 | 60 | `grade`, `carga`, `grandeza`, `metodo`, `niveis`, `rodadas`, `SSPE`, `SSLF`, `MSPE`, `MSLF`, `F`, `gl1`, `gl2`, `p`, `BF_t`, `BF_gl`, `BF_p`, `BF_corte`, `desvio_reta_rms`, `erro_puro_dp`, `media_menos_reta_n0`, `media_menos_reta_n1`, `media_menos_reta_nmax`, `nmax` |
| `campanha-1/dados/inicio-por-sessao.csv` | 64887 | 884 | `grade`, `carga`, `cache`, `auth`, `n`, `rep`, `sessao`, `criacao_s`, `navegacao_s`, `titulo_s`, `carga_s` |
| `campanha-1/dados/memoria-por-rodada.csv` | 75761 | 507 | `grade`, `carga`, `cache`, `auth`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `acoes_ok`, `acoes_erro`, `acoes_por_sessao`, `acoes_fracao_min`, `lat_p50_s`, `lat_p95_s`, `lat_max_s`, `benchmarks_terminados`, `estados_fim` |
| `campanha-1/dados/normalidade-e-bootstrap.csv` | 7077 | 60 | `grade`, `carga`, `grandeza`, `metodo`, `pontos`, `inclinacao`, `ic95_t`, `ic95_bootstrap_de`, `ic95_bootstrap_ate`, `ic95_bootstrap_meia_largura`, `bootstrap_sobre_t`, `shapiro_w`, `shapiro_p` |
| `campanha-1/dados/normalidade-e-bootstrap.md` | 489 | | |
| `campanha-1/dados/pss-por-tipo-n1.csv` | 15074 | 189 | `carga`, `grade`, `tipo`, `familia`, `pss_mib` |
| `campanha-1/dados/tabela.md` | 34858 | | |
| `campanha-1/figuras/campanha-acoes-latencia-todomvc.png` | 109215 | | |
| `campanha-1/figuras/campanha-inicio-por-fase-motionmark.png` | 113933 | | |
| `campanha-1/figuras/campanha-inicio-por-fase-speedometer.png` | 115870 | | |
| `campanha-1/figuras/campanha-inicio-por-fase-todomvc.png` | 114089 | | |
| `campanha-1/figuras/campanha-memoria-por-sessoes-motionmark.png` | 219914 | | |
| `campanha-1/figuras/campanha-memoria-por-sessoes-speedometer.png` | 236805 | | |
| `campanha-1/figuras/campanha-memoria-por-sessoes-todomvc.png` | 218494 | | |
| `campanha-1/figuras/campanha-processador-por-sessoes-motionmark.png` | 179606 | | |
| `campanha-1/figuras/campanha-processador-por-sessoes-speedometer.png` | 164123 | | |
| `campanha-1/figuras/campanha-processador-por-sessoes-todomvc.png` | 182515 | | |
| `campanha-1/figuras/campanha-pss-por-processo-n1-motionmark.png` | 129666 | | |
| `campanha-1/figuras/campanha-pss-por-processo-n1-speedometer.png` | 130133 | | |
| `campanha-1/figuras/campanha-pss-por-processo-n1-todomvc.png` | 127230 | | |

## compat-2x2

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `compat-2x2/dados/ajustes.csv` | 20447 | 236 | `celula`, `grandeza`, `metodo_ou_parte`, `a`, `a_ic95`, `b_por_sessao`, `b_ic95`, `b_se`, `r2`, `gl`, `pontos` |
| `compat-2x2/dados/inicio-por-sessao.csv` | 9163 | 240 | `celula`, `n`, `rep`, `sessao`, `criacao_s`, `navegacao_s` |
| `compat-2x2/dados/por-rodada.csv` | 17533 | 96 | `celula`, `orquestrador`, `imagem`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `mem_navegador_mib`, `mem_orquestrador_mib`, `mem_podman.service_mib`, `mem_ui_mib`, `mem_conmon_mib`, `cpu_navegador_nucleos`, `cpu_orquestrador_nucleos`, `cpu_podman.service_nucleos`, `cpu_ui_nucleos`, `cpu_conmon_nucleos`, `cobertura_cpu_processos`, `acoes_ok`, `acoes_erro`, `acoes_fracao_min`, `lat_p50_s`, `lat_p95_s` |
| `compat-2x2/dados/por-tipo-por-rodada.csv` | 128190 | 1560 | `celula`, `n`, `rep`, `falhou`, `tipo`, `familia`, `cpu_nucleos`, `pss_mib` |
| `compat-2x2/dados/tabela.md` | 6158 | | |
| `compat-2x2/figuras/compat-2x2-por-processo.png` | 169475 | | |
| `compat-2x2/figuras/compat-2x2-por-sessao.png` | 173478 | | |
| `compat-2x2/figuras/compat-2x2-retas.png` | 193781 | | |

## gpu-cdp

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `gpu-cdp/dados/ajustes.csv` | 3795 | 50 | `celula`, `grandeza`, `metodo_ou_tipo`, `a`, `a_ic95`, `b_por_sessao`, `b_ic95`, `b_se`, `r2`, `gl`, `pontos` |
| `gpu-cdp/dados/por-rodada.csv` | 6767 | 48 | `celula`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `vram_mib`, `vram_max_mib`, `vram_total_mib`, `gpu_uso_pct`, `qps_mediana`, `qps_min`, `renderizadores` |
| `gpu-cdp/dados/tabela.md` | 2860 | | |
| `gpu-cdp/figuras/gpu-cdp.png` | 136897 | | |

## inicio-fases

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `inicio-fases/dados/por-rodada.csv` | 19618 | 120 | `celula`, `orquestrador`, `imagem`, `cache`, `rep`, `falhou`, `aquecimento_falhou`, `criacao_s`, `navegacao_s`, `titulo_s`, `pronta_s`, `fechamento_s`, `distribuicao_s`, `conteiner_s`, `servico_s`, `navegador_s`, `registro_s`, `cliente_rede_s`, `total_servidor_s`, `colchete_iniciado_s`, `colchete_servico_s`, `colchete_criada_s` |
| `inicio-fases/dados/tabela.md` | 4478 | | |
| `inicio-fases/figuras/inicio-fases.png` | 164731 | | |

## limite-escala

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `limite-escala/dados/degraus.csv` | 303833 | 2196 | `data`, `grade`, `rep`, `k`, `abertas`, `ok`, `causa`, `abertura_s`, `acao_p50_s`, `acao_p99_s`, `acao_max_s`, `atraso_p99_s`, `acoes_por_s`, `pedidas_por_s`, `mem_usada_gib`, `cpu_ocupado`, `psi_cpu_avg10`, `linhas_r`, `linhas_d`, `acoes_erro`, `cpu_podman_nucleos`, `cpu_servicos_grade_nucleos`, `roubado`, `protocolo` |
| `limite-escala/dados/resumo.md` | 3389 | | |
| `limite-escala/dados/retas-da-subida.csv` | 540 | 6 | `data`, `grade`, `recurso`, `pontos`, `k_ate`, `a`, `b`, `r2`, `n_previsto_16vcpu_62_7gib` |
| `limite-escala/dados/subidas.csv` | 3849 | 24 | `data`, `protocolo`, `grade`, `rep`, `inicio_rapido`, `n_ok`, `n_falha`, `causa`, `detalhe`, `parada`, `n_max_abertas`, `n_ritmo`, `abertas_no_ritmo`, `piloto`, `previsto_cpu`, `previsto_mem`, `valida`, `roubado_max_degrau` |
| `limite-escala/figuras/limite-escala-atraso.png` | 171378 | | |
| `limite-escala/figuras/limite-escala-retas.png` | 452175 | | |
| `limite-escala/figuras/limite-escala.png` | 345472 | | |

## limite-sessoes

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `limite-sessoes/dados/por-degrau.csv` | 5762 | 118 | `grade`, `rep`, `k`, `fracao_acoes`, `mem_vm_mib`, `disponivel_min_mib`, `cpu_vm_nucleos` |
| `limite-sessoes/dados/por-subida.csv` | 2345 | 13 | `grade`, `rep`, `falhou`, `registro_incompleto`, `limite`, `n_ok`, `n_sustentado`, `n_falha`, `causa`, `detalhe`, `memtotal_mib`, `nproc` |
| `limite-sessoes/dados/tabela.md` | 3570 | | |
| `limite-sessoes/figuras/limite-sessoes.png` | 189214 | | |

## ng-dev/campanha-1

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/campanha-1/dados/ajuste-memoria.csv` | 1341 | 18 | `grade`, `carga`, `metodo`, `M0_mib`, `M0_mib_ic95`, `m_mib_por_sessao`, `m_mib_por_sessao_ic95`, `r2`, `pontos` |
| `ng-dev/campanha-1/dados/ajuste-processador.csv` | 889 | 12 | `grade`, `carga`, `metodo`, `c0_nucleos`, `c0_nucleos_ic95`, `c_nucleos_por_sessao`, `c_nucleos_por_sessao_ic95`, `r2`, `pontos` |
| `ng-dev/campanha-1/dados/comparacao.csv` | 9019 | 99 | `carga`, `grade`, `grandeza`, `metodo`, `n`, `parte`, `aqui`, `aqui_ic`, `intercepto_aqui`, `intercepto_outubro`, `ok`, `outubro`, `outubro_dp`, `outubro_ic` |
| `ng-dev/campanha-1/dados/comparacao.md` | 10230 | | |
| `ng-dev/campanha-1/dados/falta-de-ajuste.csv` | 5248 | 30 | `grade`, `carga`, `grandeza`, `metodo`, `niveis`, `rodadas`, `SSPE`, `SSLF`, `MSPE`, `MSLF`, `F`, `gl1`, `gl2`, `p`, `BF_t`, `BF_gl`, `BF_p`, `BF_corte`, `desvio_reta_rms`, `erro_puro_dp`, `media_menos_reta_n0`, `media_menos_reta_n1`, `media_menos_reta_nmax`, `nmax` |
| `ng-dev/campanha-1/dados/inicio-por-sessao.csv` | 21458 | 318 | `grade`, `carga`, `cache`, `auth`, `n`, `rep`, `sessao`, `criacao_s`, `navegacao_s`, `titulo_s`, `carga_s` |
| `ng-dev/campanha-1/dados/memoria-por-rodada.csv` | 19752 | 141 | `grade`, `carga`, `cache`, `auth`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `acoes_ok`, `acoes_erro`, `acoes_por_sessao`, `acoes_fracao_min`, `lat_p50_s`, `lat_p95_s`, `lat_max_s`, `benchmarks_terminados`, `estados_fim` |
| `ng-dev/campanha-1/dados/normalidade-e-bootstrap.csv` | 3381 | 30 | `grade`, `carga`, `grandeza`, `metodo`, `pontos`, `inclinacao`, `ic95_t`, `ic95_bootstrap_de`, `ic95_bootstrap_ate`, `ic95_bootstrap_meia_largura`, `bootstrap_sobre_t`, `shapiro_w`, `shapiro_p` |
| `ng-dev/campanha-1/dados/normalidade-e-bootstrap.md` | 488 | | |
| `ng-dev/campanha-1/dados/pss-por-tipo-n1.csv` | 8535 | 117 | `carga`, `grade`, `tipo`, `familia`, `pss_mib` |
| `ng-dev/campanha-1/dados/tabela.md` | 20179 | | |
| `ng-dev/campanha-1/figuras/campanha-acoes-latencia-todomvc.png` | 96501 | | |
| `ng-dev/campanha-1/figuras/campanha-inicio-por-fase-motionmark.png` | 53806 | | |
| `ng-dev/campanha-1/figuras/campanha-inicio-por-fase-speedometer.png` | 54935 | | |
| `ng-dev/campanha-1/figuras/campanha-inicio-por-fase-todomvc.png` | 88115 | | |
| `ng-dev/campanha-1/figuras/campanha-memoria-e-processador-por-sessoes-todomvc-comparada.png` | 230232 | | |
| `ng-dev/campanha-1/figuras/campanha-memoria-por-sessoes-motionmark.png` | 125430 | | |
| `ng-dev/campanha-1/figuras/campanha-memoria-por-sessoes-speedometer.png` | 126234 | | |
| `ng-dev/campanha-1/figuras/campanha-memoria-por-sessoes-todomvc-comparada.png` | 219626 | | |
| `ng-dev/campanha-1/figuras/campanha-memoria-por-sessoes-todomvc.png` | 198059 | | |
| `ng-dev/campanha-1/figuras/campanha-processador-por-sessoes-motionmark.png` | 108417 | | |
| `ng-dev/campanha-1/figuras/campanha-processador-por-sessoes-speedometer.png` | 102768 | | |
| `ng-dev/campanha-1/figuras/campanha-processador-por-sessoes-todomvc-comparada.png` | 201669 | | |
| `ng-dev/campanha-1/figuras/campanha-processador-por-sessoes-todomvc.png` | 158239 | | |
| `ng-dev/campanha-1/figuras/campanha-pss-por-processo-n1-motionmark.png` | 76067 | | |
| `ng-dev/campanha-1/figuras/campanha-pss-por-processo-n1-speedometer.png` | 78364 | | |
| `ng-dev/campanha-1/figuras/campanha-pss-por-processo-n1-todomvc.png` | 122241 | | |

## ng-dev/compat-2x2

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/compat-2x2/dados/ajustes.csv` | 22597 | 252 | `celula`, `grandeza`, `metodo_ou_parte`, `a`, `a_ic95`, `b_por_sessao`, `b_ic95`, `b_se`, `r2`, `gl`, `pontos` |
| `ng-dev/compat-2x2/dados/inicio-por-sessao.csv` | 9163 | 240 | `celula`, `n`, `rep`, `sessao`, `criacao_s`, `navegacao_s` |
| `ng-dev/compat-2x2/dados/por-rodada.csv` | 17501 | 96 | `celula`, `orquestrador`, `imagem`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `mem_navegador_mib`, `mem_orquestrador_mib`, `mem_podman.service_mib`, `mem_ui_mib`, `mem_conmon_mib`, `cpu_navegador_nucleos`, `cpu_orquestrador_nucleos`, `cpu_podman.service_nucleos`, `cpu_ui_nucleos`, `cpu_conmon_nucleos`, `cobertura_cpu_processos`, `acoes_ok`, `acoes_erro`, `acoes_fracao_min`, `lat_p50_s`, `lat_p95_s` |
| `ng-dev/compat-2x2/dados/por-tipo-por-rodada.csv` | 136881 | 1629 | `celula`, `n`, `rep`, `falhou`, `tipo`, `familia`, `cpu_nucleos`, `pss_mib` |
| `ng-dev/compat-2x2/dados/tabela.md` | 6195 | | |
| `ng-dev/compat-2x2/figuras/compat-2x2-por-processo.png` | 159808 | | |
| `ng-dev/compat-2x2/figuras/compat-2x2-por-sessao.png` | 164519 | | |
| `ng-dev/compat-2x2/figuras/compat-2x2-retas.png` | 171827 | | |

## ng-dev/gpu-cdp

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/gpu-cdp/dados/ajustes.csv` | 3638 | 48 | `celula`, `grandeza`, `metodo_ou_tipo`, `a`, `a_ic95`, `b_por_sessao`, `b_ic95`, `b_se`, `r2`, `gl`, `pontos` |
| `ng-dev/gpu-cdp/dados/por-rodada.csv` | 6769 | 48 | `celula`, `n`, `n_abertas`, `rep`, `falhou`, `amostras_janela`, `mem_cgroup_mib`, `mem_pss_mib`, `mem_vm_mib`, `cpu_cgroup_nucleos`, `cpu_vm_nucleos`, `vram_mib`, `vram_max_mib`, `vram_total_mib`, `gpu_uso_pct`, `qps_mediana`, `qps_min`, `renderizadores` |
| `ng-dev/gpu-cdp/dados/tabela.md` | 2860 | | |
| `ng-dev/gpu-cdp/figuras/gpu-cdp.png` | 131114 | | |

## ng-dev/inicio-fases

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/inicio-fases/dados/por-rodada.csv` | 13594 | 80 | `celula`, `orquestrador`, `imagem`, `cache`, `rep`, `falhou`, `aquecimento_falhou`, `criacao_s`, `navegacao_s`, `titulo_s`, `pronta_s`, `fechamento_s`, `distribuicao_s`, `conteiner_s`, `servico_s`, `navegador_s`, `registro_s`, `cliente_rede_s`, `total_servidor_s`, `colchete_iniciado_s`, `colchete_servico_s`, `colchete_criada_s` |
| `ng-dev/inicio-fases/dados/tabela.md` | 3702 | | |
| `ng-dev/inicio-fases/figuras/inicio-fases.png` | 129488 | | |

## ng-dev/limite-escala

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/limite-escala/dados/comparacao.md` | 7948 | | |
| `ng-dev/limite-escala/dados/degraus.csv` | 321740 | 2350 | `data`, `grade`, `rep`, `k`, `abertas`, `ok`, `causa`, `abertura_s`, `acao_p50_s`, `acao_p99_s`, `acao_max_s`, `atraso_p99_s`, `acoes_por_s`, `pedidas_por_s`, `mem_usada_gib`, `cpu_ocupado`, `psi_cpu_avg10`, `linhas_r`, `linhas_d`, `acoes_erro`, `cpu_podman_nucleos`, `cpu_servicos_grade_nucleos`, `roubado`, `protocolo` |
| `ng-dev/limite-escala/dados/resumo.md` | 2898 | | |
| `ng-dev/limite-escala/dados/retas-da-subida.csv` | 354 | 4 | `data`, `grade`, `recurso`, `pontos`, `k_ate`, `a`, `b`, `r2`, `n_previsto_16vcpu_62_7gib` |
| `ng-dev/limite-escala/dados/subidas.csv` | 2722 | 17 | `data`, `protocolo`, `grade`, `rep`, `inicio_rapido`, `n_ok`, `n_falha`, `causa`, `detalhe`, `parada`, `n_max_abertas`, `n_ritmo`, `abertas_no_ritmo`, `piloto`, `previsto_cpu`, `previsto_mem`, `valida`, `roubado_max_degrau`, `interface_aberta` |
| `ng-dev/limite-escala/figuras/limite-escala-atraso-comparada.png` | 216479 | | |
| `ng-dev/limite-escala/figuras/limite-escala-atraso.png` | 163369 | | |
| `ng-dev/limite-escala/figuras/limite-escala-comparada.png` | 371283 | | |
| `ng-dev/limite-escala/figuras/limite-escala-retas-comparada.png` | 496216 | | |
| `ng-dev/limite-escala/figuras/limite-escala-retas.png` | 355133 | | |
| `ng-dev/limite-escala/figuras/limite-escala-unica.png` | 595282 | | |
| `ng-dev/limite-escala/figuras/limite-escala.png` | 277635 | | |

## ng-dev/limite-sessoes

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/limite-sessoes/dados/comparacao.md` | 851 | | |
| `ng-dev/limite-sessoes/dados/por-degrau.csv` | 1971 | 44 | `grade`, `rep`, `k`, `fracao_acoes`, `mem_vm_mib`, `disponivel_min_mib`, `cpu_vm_nucleos` |
| `ng-dev/limite-sessoes/dados/por-subida.csv` | 605 | 4 | `grade`, `rep`, `falhou`, `registro_incompleto`, `limite`, `n_ok`, `n_sustentado`, `n_falha`, `causa`, `detalhe`, `memtotal_mib`, `nproc` |
| `ng-dev/limite-sessoes/dados/tabela.md` | 1434 | | |
| `ng-dev/limite-sessoes/figuras/limite-sessoes-comparada.png` | 229261 | | |
| `ng-dev/limite-sessoes/figuras/limite-sessoes.png` | 158510 | | |

## ng-dev/r1-protocolos

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/r1-protocolos/dados/matriz.md` | 531 | | |
| `ng-dev/r1-protocolos/dados/resumo.json` | 631 | | |

## ng-dev/r3-comparativo

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/r3-comparativo/dados/matriz.md` | 4797 | | |
| `ng-dev/r3-comparativo/dados/resumo.csv` | 371 | 2 | `rodada`, `servicos_b_falham`, `servicos_b_aplicaveis`, `infra_falham`, `infra_aplicaveis`, `hospedeiro_falham`, `hospedeiro_aplicaveis`, `total_falham`, `total_aplicaveis`, `rota_estado_expoe_b`, `rota_estado_http`, `lan`, `erros` |

## ng-dev/r4-vulnerabilidades

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/r4-vulnerabilidades/dados/resumo.json` | 39209 | | |
| `ng-dev/r4-vulnerabilidades/dados/tabela.md` | 7157 | | |

## ng-dev/r6-navegadores

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/r6-navegadores/dados/resumo.json` | 2404 | | |
| `ng-dev/r6-navegadores/dados/tabela.md` | 2045 | | |

## ng-dev/segunda-iteracao

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `ng-dev/segunda-iteracao/dados/f2-shmem/tabela.md` | 1097 | | |
| `ng-dev/segunda-iteracao/dados/t3-2x2-810/tabela.md` | 5310 | | |

## r1-protocolos

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `r1-protocolos/dados/matriz.md` | 5460 | | |
| `r1-protocolos/dados/resumo.json` | 7994 | | |

## r3-comparativo

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `r3-comparativo/dados/matriz.md` | 13271 | | |
| `r3-comparativo/dados/resumo.csv` | 767 | 7 | `rodada`, `servicos_b_falham`, `servicos_b_aplicaveis`, `infra_falham`, `infra_aplicaveis`, `hospedeiro_falham`, `hospedeiro_aplicaveis`, `total_falham`, `total_aplicaveis`, `rota_estado_expoe_b`, `rota_estado_http`, `lan`, `erros` |

## r3-isolamento

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `r3-isolamento/dados/matriz-2026-11-03.md` | 14639 | | |
| `r3-isolamento/dados/matriz.md` | 2660 | | |
| `r3-isolamento/dados/resumo.json` | 17289 | | |

## r4-vulnerabilidades

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `r4-vulnerabilidades/dados/resumo.json` | 40150 | | |
| `r4-vulnerabilidades/dados/tabela.md` | 8965 | | |

## r6-navegadores

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `r6-navegadores/dados/resumo.json` | 11215 | | |
| `r6-navegadores/dados/tabela.md` | 8774 | | |

## segunda-iteracao

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `segunda-iteracao/dados/f2/repouso.md` | 1832 | | |
| `segunda-iteracao/dados/f2/tabela.md` | 5333 | | |
| `segunda-iteracao/dados/f3/repouso.md` | 1668 | | |
| `segunda-iteracao/dados/f3/tabela.md` | 8541 | | |
| `segunda-iteracao/dados/t3-2x2-750/tabela.md` | 5334 | | |
| `segunda-iteracao/dados/t3-2x2-810/tabela.md` | 5328 | | |

## dimensionamento

| Arquivo | Bytes | Linhas de dados | Colunas |
|---|---|---|---|
| `dimensionamento/dados/dimensionamento.csv` | 683 | 4 | `configuracao`, `origem_da_reta`, `reta_medida_ate_sessoes`, `limite_utilizavel_medido`, `vcpu_a`, `vcpu_b_por_sessao`, `vcpu_r2`, `mem_a_gib`, `mem_b_gib_por_sessao`, `mem_r2`, `vcpu_n25`, `mem_gib_n25`, `vcpu_n50`, `mem_gib_n50`, `vcpu_n100`, `mem_gib_n100` |
| `dimensionamento/dados/resumo.md` | 978 | | |
