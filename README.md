# tcc-experimentos

Dados dos experimentos do trabalho de conclusão de curso **"Flotilha: projeto e avaliação de uma grade de navegadores
sob demanda para automação web"**, de Eliel Floriano Resende do Prado, orientado pelo Prof. Me. Luís Ricardo Cândido
Côrtes (Engenharia de Computação, Universidade de Uberaba, 2026).

Aqui estão as tabelas calculadas em cada estudo e os gráficos, para quem quiser conferir os números do TCC ou
compará-los com outras medições. Os dados brutos e os programas de coleta e de análise não estão neste repositório:
ficam com o autor e podem ser pedidos pelo contato que consta no TCC.

Nos dados, a Flotilha aparece também com o nome que tinha durante as medições, Selenoid NG (`selenoid-ng`, `ng`).

Versão desta cópia: 15 dez. 2026, gerada do commit `893e269` do repositório do TCC.

*Data from the experiments of the undergraduate thesis "Flotilha: design and evaluation of an on-demand browser grid
for web automation" by Eliel Floriano Resende do Prado, advised by Prof. Luís Ricardo Cândido Côrtes (Computer
Engineering, Universidade de Uberaba, Brazil, 2026). This repository holds the computed tables and the charts of each
study. The raw data and the collection and analysis scripts are kept by the author and are available on request.
File and column names are in Portuguese; there is a short glossary at the end.*

## Como está organizado

Cada pasta é um estudo do TCC. Dentro dela:

| Pasta | O que tem |
|---|---|
| `dados/` | as tabelas calculadas a partir das medições, em CSV, Markdown (`.md`) e JSON |
| `figuras/` | quando há, os gráficos do estudo, em PNG |

A pasta `ng-dev/` tem uma subpasta por estudo refeito com a versão final da Flotilha, de 11 a 17 e em 25 nov. 2026,
cada uma com essa mesma estrutura. As pastas da raiz são os estudos feitos antes, de 20 out. a 10 nov. 2026; o
`dimensionamento/` usa as retas das duas rodadas.

O arquivo [`INDICE.md`](INDICE.md) lista todos os arquivos de dados e figuras e, para cada CSV, as colunas e o número de linhas.

Em quase todo estudo há um `tabela.md` ou um `resumo.md`: é o resultado do estudo já escrito em forma de tabela, e o
melhor lugar para começar. Os CSV trazem os mesmos números com mais casas e, nos arquivos `por-rodada`, `por-degrau`
e parecidos, uma linha por medição.

## Os estudos

| Estudo | Pergunta | Seção do TCC |
|---|---|---|
| `r1-protocolos/` | Cada biblioteca cliente (Selenium, Playwright, Puppeteer) abre sessão em cada grade? | 4.2 |
| `r6-navegadores/` | Que versão de navegador cada grade entrega, e quão longe da publicada? | 4.3 |
| `r4-vulnerabilidades/` | Quantas vulnerabilidades conhecidas alcançam o orquestrador original e o da Flotilha? | 4.4.1 |
| `r3-isolamento/` | De dentro de uma sessão da Flotilha, o que se alcança de outra sessão e do hospedeiro, antes e depois da correção? | 4.4.2 |
| `r3-comparativo/` | A mesma pergunta no Selenoid original, nos dois modos do Selenium Grid 4 e na Flotilha | 4.4.2 e 4.4.3 |
| `campanha-1/` | Memória e processador por sessão nas quatro configurações, em três cargas | 4.5.1 |
| `compat-2x2/` | Quanto da diferença entre a Flotilha e o original é do orquestrador e quanto é da imagem? | 4.5.2 |
| `segunda-iteracao/` | Diagnóstico de memória e efeito das correções de memória | 4.5.2 |
| `inicio-fases/` | Em que fase vai o tempo de abrir uma sessão? | 4.5.3 |
| `gpu-cdp/` | Quanto o processador gráfico tira do processador central no perfil de interface rica? | 4.5.4 |
| `limite-sessoes/` | Quantas sessões cabem na máquina virtual de 4 vCPU e 4 GiB, medido contra o previsto? | 4.6.1 |
| `limite-escala/` | E na máquina virtual de 16 vCPU e 64 GiB, até onde cada grade mantém o ritmo da carga? | 4.6.2 |
| `dimensionamento/` | Que processador e que memória a máquina precisa ter para um dado número de sessões? | 4.6.3 |
| `ng-dev/` | Os estudos da Flotilha refeitos com a versão final, de 11 a 17 e em 25 nov. 2026 | 4.2 a 4.7 |

## Onde está cada tabela e figura do TCC

Os números de tabela, quadro e figura são os do texto do TCC. Quando há duas pastas, a da raiz traz as
medições feitas antes (versão das campanhas, Selenoid original e Selenium Grid), e a do `ng-dev/`, as da versão final.

| No TCC | Arquivos |
|---|---|
| Quadro 3, bibliotecas por configuração | `r1-protocolos/dados/matriz.md`, `ng-dev/r1-protocolos/dados/matriz.md` |
| Tabela 1, versões de navegador | `r6-navegadores/dados/tabela.md` (e `resumo.json`); as de novembro, em `ng-dev/r6-navegadores/dados/tabela.md` |
| Tabela 2, vulnerabilidades | `r4-vulnerabilidades/dados/tabela.md`, `ng-dev/r4-vulnerabilidades/dados/tabela.md` |
| Figura 11, caminhos entre sessões (diagrama) | desenhada a partir de `r3-isolamento/dados/matriz.md` e `matriz-2026-11-03.md` |
| Tabela 3, alcance entre sessões | `r3-comparativo/dados/matriz.md` e `resumo.csv`; a versão final, em `ng-dev/r3-comparativo/dados/` |
| Tabela 4, custo fixo e por sessão | `campanha-1/dados/ajuste-memoria.csv` e `ajuste-processador.csv` (resumidos em `tabela.md`); a versão final, em `ng-dev/campanha-1/dados/` |
| Figura 12, memória e processador por sessões | `ng-dev/campanha-1/figuras/campanha-memoria-e-processador-por-sessoes-todomvc-comparada.png`; os pontos, em `memoria-por-rodada.csv` das duas pastas |
| Tabela 5, efeitos do orquestrador e da imagem | `compat-2x2/dados/tabela.md`, `ng-dev/compat-2x2/dados/tabela.md` |
| Figura 13, as quatro combinações | `ng-dev/compat-2x2/figuras/compat-2x2-retas.png`; os pontos, em `ng-dev/compat-2x2/dados/por-rodada.csv` |
| Diagnóstico e correções de memória (texto da 4.5.2) | `segunda-iteracao/dados/f2/` e `f3/`, `ng-dev/segunda-iteracao/dados/` |
| Tabela 6, tempo de abrir uma sessão | `inicio-fases/dados/tabela.md`, `ng-dev/inicio-fases/dados/tabela.md` |
| Figura 14, fases do início | `inicio-fases/figuras/inicio-fases.png` |
| Tabela 7, quadros por segundo e memória de vídeo | `gpu-cdp/dados/tabela.md`, `ng-dev/gpu-cdp/dados/tabela.md` |
| Figura 15, com e sem a placa | `gpu-cdp/figuras/gpu-cdp.png`; os pontos, em `gpu-cdp/dados/por-rodada.csv` |
| Tabela 8, sessões na máquina de 4 GiB | `limite-sessoes/dados/tabela.md`, `ng-dev/limite-sessoes/dados/tabela.md` |
| Figura 16, memória medida e prevista | `ng-dev/limite-sessoes/figuras/limite-sessoes-comparada.png`; os pontos, em `por-degrau.csv` das duas pastas |
| Tabela 9, sessões na máquina de 16 vCPU | `limite-escala/dados/subidas.csv` e `retas-da-subida.csv`, e os mesmos em `ng-dev/limite-escala/dados/` |
| Figura 17, processador, memória e atraso | `ng-dev/limite-escala/figuras/limite-escala-unica.png`; os pontos, em `degraus.csv` das duas pastas |
| Tabela 10, processador e memória estimados | `dimensionamento/dados/dimensionamento.csv` (resumido em `resumo.md`) |
| Tabela 11, retas da máquina inteira e sessões previstas | as retas, nas linhas de método `vm` de `ajuste-memoria.csv` e `ajuste-processador.csv` (`campanha-1` e `ng-dev/campanha-1`); as previsões, em `limite-sessoes/dados/tabela.md` e nas colunas `previsto_cpu` e `previsto_mem` de `limite-escala/dados/subidas.csv`, e nos mesmos arquivos do `ng-dev/` |

No TCC os valores aparecem arredondados e com vírgula decimal; nos CSV, com ponto e mais casas.

As pastas `figuras/` trazem também gráficos que não entraram no texto, como os das cargas Speedometer e MotionMark.
Nos gráficos de retas por número de sessões (`campanha-1`, `compat-2x2` e `gpu-cdp`), cada ponto é a média das
repetições do nível, e a barra vai do menor ao maior valor medido.

## O que os arquivos citam e não está aqui

Alguns arquivos `.md` citam o programa que os gerou (`analise/regerar.py` e outros da pasta `analise/`), uma pasta
de dados brutos (`dados/brutos/...`) ou o diário do estudo (`LOG`). Esses arquivos ficaram com o autor.

As rodadas que ficaram fora da análise aparecem listadas no `tabela.md` ou no `resumo.md` do estudo, quase sempre com um motivo curto,
e, nos CSV por rodada, marcadas numa coluna: `falhou` na maioria dos estudos, `valida` e `piloto` no `subidas.csv`
de `limite-escala`. Algumas subidas tiradas por decisão registrada no diário (em `limite-sessoes`) aparecem só no
`tabela.md`. O motivo em detalhe está no diário do estudo.

Dois números do texto do TCC não estão nas tabelas:

- a memória total da máquina virtual de 64 GiB, 64.241 MiB (Apêndice A.2), lida na primeira amostra de cada subida,
  que está nos dados brutos;
- o acréscimo por sessão nas quatro subidas da versão final na máquina de 16 vCPU, de 0,139 a 0,143 vCPU e de 0,302
  a 0,304 GiB (seção 4.6.3). O `ng-dev/limite-escala/dados/retas-da-subida.csv` traz só a primeira subida; as quatro
  podem ser refeitas com o `degraus.csv` da mesma pasta, ajustando uma reta por mínimos quadrados em cada subida da
  grade `selenoid-ng`, da 1ª sessão até o limite utilizável (coluna `n_ritmo` de `subidas.csv`), com o processador
  em vCPU (`cpu_ocupado` × 16) e a memória em `mem_usada_gib`.

Também não estão aqui o código da Flotilha e o das imagens de navegador, que são privados.

## Marcadores

Antes da publicação, alguns valores que identificam o laboratório do autor foram trocados por marcadores. Nenhum
número medido mudou.

| Marcador | O que substitui |
|---|---|
| `<experimento>`, `<home>` | caminhos de pastas na máquina do autor ou nas máquinas virtuais do laboratório |
| `<usuario>` | o nome de usuário do autor nas máquinas do laboratório |
| `<lan-xxxx>` | um endereço da rede local do laboratório; cada máquina tem sempre o mesmo código de quatro caracteres |
| `<porta-ssh>`, `<servico>`, `<dominio>` | a porta do acesso remoto das máquinas virtuais, o nome de um serviço da grade e o domínio por onde ela é acessada |
| `<placa-de-video>` | o identificador da placa de vídeo como o sistema o informa (o fabricante fica) |
| `<opcao-de-saida>`, `<auxiliar-de-saida>`, `<intermediario>`, `<servico-externo>`, `<dns-curinga>` | uma opção de sessão, um processo e os serviços de rede usados nos testes de isolamento |
| `<auxiliar>` | o nome de um processo auxiliar da imagem do navegador, fora do escopo do TCC; o consumo dele continua nas tabelas |

O nome do perfil da placa de vídeo virtual foi retirado sem marcador: onde ele aparecia, ficou só "GPU" (por
exemplo, "GPU (chrome:gpu)"). Os endereços que começam por `10.88.`, `10.89.` e `169.254.` são das
redes internas que o Podman cria para os contêineres, iguais em qualquer instalação, e ficaram como estavam.

Nas mensagens de erro do Playwright guardadas em `r1-protocolos`, os trechos `<selenium>` e `<ws connecting>` são da
própria biblioteca, não marcadores.

## Licença e citação

Os dados, as figuras e os textos deste repositório estão sob a licença Creative Commons Atribuição 4.0 Internacional
(CC BY 4.0, `LICENSE-CC-BY-4.0.txt`): podem ser copiados, adaptados e redistribuídos, desde que se cite a autoria.

Para citar: PRADO, Eliel Floriano Resende do. **tcc-experimentos**: dados do trabalho de conclusão de curso
"Flotilha: projeto e avaliação de uma grade de navegadores sob demanda para automação web". Uberaba: Universidade de
Uberaba, 2026.

## Glossário (pt → en)

| Termo | Significado |
|---|---|
| grade, sessão | grid, session |
| rodada, repetição (`rep`, `r1`…) | round, repetition |
| `n` | number of simultaneous sessions |
| carga | workload |
| quente / frio | warm / cold cache |
| degrau, subida | step, ramp (session limit studies) |
| ajuste, reta | fit, regression line |
| custo fixo (`M0`, `c0`) / por sessão (`m`, `c`) | fixed cost (intercept) / per-session cost (slope) |
| memória da VM, grupo de controle | VM memory, control group (cgroup) |
| `ic95` | half-width of the 95% confidence interval |
| antes / depois | before / after the fix |
