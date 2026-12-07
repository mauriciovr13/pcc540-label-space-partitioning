# Particionamento do Espaço de Rótulos para Classificação Multirrótulo

Trabalho prático da disciplina PCC540 — Programação Linear e Inteira
(Programa de Pós-Graduação em Ciência da Computação, UFLA, 2026/2).

**Autor:** Maurício Vieira dos Reis

**Relatório final:** [`fase4/trabalho_pratico_fase4.pdf`](fase4/trabalho_pratico_fase4.pdf)

## O problema

Em classificação multirrótulo, cada instância pode ter vários rótulos ao mesmo tempo.
Particionar o espaço de rótulos é dividir os rótulos em grupos de rótulos relacionados,
para que cada grupo possa ser tratado por um classificador próprio. O número de grupos $K$
não é fixado: com $n$ rótulos, ele pode variar entre $2$ e $n-2$.

A associação entre os rótulos $i$ e $j$ é a coocorrência observada menos a esperada ao
acaso,

$$s_{ij} = a_{ij} - \frac{a_i\,a_j}{m},$$

em que $m$ é o número de instâncias, $a_i$ o número de instâncias com o rótulo $i$ e
$a_{ij}$ o número de instâncias com os dois rótulos. O objetivo é encontrar a partição que
maximiza a soma de $s_{ij}$ dos pares que ficam no mesmo grupo.

## Fases do trabalho

| Fase | Conteúdo | Relatório | Notebook |
|---|---|---|---|
| 0 | Proposta do problema | [PDF](fase0/trabalho_pratico_fase0.pdf) | — |
| 1 | Coleta e caracterização dos dados: tamanho das instâncias, qualidade e viabilidade | [PDF](fase1/trabalho_pratico_fase1.pdf) | [`analise_exploratoria.ipynb`](fase1/analise_exploratoria.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mauriciovr13/pcc540-label-space-partitioning/blob/main/fase1/analise_exploratoria.ipynb) |
| 2 | Modelagem matemática: modelo de Programação Linear Inteira resolvido com o CBC (tempo, *gap*, número de variáveis e restrições) | [PDF](fase2/trabalho_pratico_fase2.pdf) | [`trabalho_pratico_fase2.ipynb`](fase2/trabalho_pratico_fase2.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mauriciovr13/pcc540-label-space-partitioning/blob/main/fase2/trabalho_pratico_fase2.ipynb) |
| 3 | Métodos heurísticos: construtiva, busca local, ILS e VNS, comparados com o modelo exato | [PDF](fase3/trabalho_pratico_fase3.pdf) | [`trabalho_pratico_fase3.ipynb`](fase3/trabalho_pratico_fase3.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mauriciovr13/pcc540-label-space-partitioning/blob/main/fase3/trabalho_pratico_fase3.ipynb) |
| 4 | Teste dos parâmetros, análise de incerteza nos dados (*bootstrap*) e relatório consolidado | [PDF](fase4/trabalho_pratico_fase4.pdf) | [`trabalho_pratico_fase4.ipynb`](fase4/trabalho_pratico_fase4.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mauriciovr13/pcc540-label-space-partitioning/blob/main/fase4/trabalho_pratico_fase4.ipynb) |

Cada fase acrescenta ao notebook da anterior: o notebook da **fase 4** reúne o modelo exato
(seções 1 a 7), as heurísticas (seção 8), o teste dos parâmetros (seção 9) e o
*bootstrap* (seção 10), e reproduz todos os resultados do relatório final.

## Estrutura

```
fase0/   proposta do problema
fase1/   análise exploratória dos dados
fase2/   modelo exato
  dados/        os 10 conjuntos de dados (.arff + .xml, formato MULAN)
  resultados/   resultados do CBC: experimento.csv, logs do solver e figuras
fase3/   heurísticas
  resultados/   heuristicas.csv e o gráfico heurística × exato
fase4/   teste dos parâmetros, bootstrap e relatório final
  resultados/   CSVs e figuras do teste dos parâmetros e do bootstrap
```

## Conjuntos de dados

Dez conjuntos de dados multirrótulo públicos, no formato MULAN, do repositório
[Cometa](https://cometa.ujaen.es):

| Conjunto | Instâncias ($m$) | Rótulos ($n$) |
|---|---:|---:|
| `yelp` | 10 806 | 5 |
| `emotions` | 593 | 6 |
| `flags` | 194 | 7 |
| `yeast` | 2 417 | 14 |
| `birds` | 645 | 19 |
| `slashdot` | 3 782 | 20 |
| `eukaryotePseAAC` | 7 766 | 22 |
| `genbase` | 662 | 27 |
| `enron` | 1 702 | 53 |
| `langlog` | 1 460 | 75 |

No `slashdot`, os dois rótulos que nunca ocorrem foram removidos (22 → 20). Os arquivos
estão em [`fase2/dados/`](fase2/dados/); os notebooks das fases 2 a 4 também baixam os
conjuntos automaticamente quando não os encontram.

## Como reproduzir

### No Google Colab

Clique no botão *Abrir no Colab* da fase desejada e use
*Ambiente de execução → Executar tudo*. Na primeira execução, a célula de preparação
instala o PuLP 2.9.0; se ela pedir, reinicie a sessão e rode de novo.

### No computador

Com Python 3.10 ou mais recente:

```bash
git clone https://github.com/mauriciovr13/pcc540-label-space-partitioning.git
cd pcc540-label-space-partitioning
python -m venv .venv && source .venv/bin/activate
pip install numpy pandas matplotlib scikit-learn liac-arff pulp==2.9.0 jupyter
jupyter lab
```

O PuLP já traz o solver CBC; não é preciso instalar mais nada.

### Reprodutibilidade

- O ILS e o VNS usam as sementes 0 a 9, e o *bootstrap* usa a semente 2024: os valores
  das soluções se repetem em qualquer máquina.
- Os tempos dependem da máquina. Os do relatório foram medidos no Google Colab
  (Intel Xeon 2,20 GHz, 2 núcleos lógicos, 12,7 GB de memória, Python 3.13, PuLP 2.9.0 e
  CBC 2.10.3).
- Tempo de execução no Colab: cerca de 2 horas para o modelo exato (seção 5, limite de
  600 s por conjunto) e cerca de 1 hora e 15 minutos para as seções 8 a 10, porque cada
  execução do ILS e do VNS roda por 5 s (heurísticas: ~17 min; teste dos parâmetros: ~33
  min; *bootstrap*: ~25 min).

## Principais resultados

- O modelo exato provou a otimalidade em 6 dos 10 conjuntos (até 14 rótulos em 600 s;
  `birds` e `eukaryotePseAAC` em 1800 s) e não encontrou solução no `enron` e no `langlog`.
- O ILS e o VNS atingiram o melhor valor conhecido nos 10 conjuntos, nas 10 sementes, em
  no máximo cerca de 1 s.
- Os resultados praticamente não dependem dos parâmetros testados; perturbações mais
  fortes chegam mais rápido à melhor solução.
- O *bootstrap* mostrou que a partição ótima é estável nos conjuntos com poucos rótulos,
  mas depende da amostra nos conjuntos com muitos rótulos raros, com perda de até 36% do
  valor.
