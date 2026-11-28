# Dermatology ML Comparison

Análise de aprendizado de máquina no dataset **Dermatology (UCI)**, comparando Random Forest, MLP e K-Means em dados originais e modificados, avaliando o impacto da remoção de atributos histopatológicos.

## Objetivo

O objetivo deste trabalho é investigar como a remoção dos atributos histopatológicos influencia o desempenho de diferentes modelos de aprendizado de máquina na análise e classificação de doenças dermatológicas.

Para isso, são comparados os resultados obtidos utilizando o conjunto de dados original e uma versão modificada, que mantém apenas os atributos clínicos e a idade.

## Dataset

Foi utilizado o dataset [Dermatology — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/33/dermatology), que contém:

- 366 instâncias;
- 34 atributos preditores;
- 6 classes de classificação;
- Valores ausentes em alguns registros.

O dataset é carregado diretamente do repositório UCI utilizando a biblioteca `ucimlrepo`.

## Metodologia

O trabalho foi dividido em duas etapas principais.

### 1. Classificação

Foram utilizados dois algoritmos:

- **Random Forest:** modelo baseado em um conjunto de árvores de decisão.
- **MLP (Multi-Layer Perceptron):** rede neural artificial de múltiplas camadas.

Os modelos foram treinados e avaliados em dois conjuntos de dados:

- **Original:** mantém todos os 34 atributos.
- **Modificado:** remove os 22 atributos histopatológicos, mantendo os 11 atributos clínicos e a idade.

A divisão dos dados foi feita em 80% para treino e 20% para teste, utilizando estratificação para preservar a proporção das classes.

Foram utilizadas métricas como accuracy, precision, recall e F1-score, além de matrizes de confusão.

### 2. Agrupamento

Foi aplicado o algoritmo **K-Means**, utilizando 6 clusters, tanto no conjunto original quanto no modificado.

Para avaliar os agrupamentos, foram utilizadas as métricas:

- **Silhouette Score:** avalia a separação entre os clusters.
- **Adjusted Rand Index (ARI):** compara os agrupamentos encontrados com as classes reais.

Também foi utilizada a técnica PCA para visualizar os clusters em duas dimensões.

## Resultados

### Classificação

Resultados obtidos no conjunto de teste:

| Modelo | Conjunto | Accuracy | F1-score (macro) |
|---|---|---:|---:|
| Random Forest | Original | 95,95% | 95,45% |
| MLP | Original | 95,95% | 95,94% |
| Random Forest | Modificado | 82,43% | 81,52% |
| MLP | Modificado | 81,08% | 77,94% |

### Agrupamento — K-Means

| Métrica | Original | Modificado |
|---|---:|---:|
| Silhouette Score | 0,2264 | 0,2125 |
| Adjusted Rand Index | 0,6983 | 0,4497 |

### Conclusão

Os resultados mostram uma redução no desempenho dos modelos de classificação após a remoção dos atributos histopatológicos.

A Random Forest e a MLP alcançaram 95,95% de accuracy utilizando o conjunto original. Com os atributos removidos, esse valor caiu para 82,43% e 81,08%, respectivamente.

No K-Means, o conjunto original também apresentou resultados superiores nas duas métricas avaliadas, especialmente no Adjusted Rand Index.

Esses resultados indicam que os atributos histopatológicos contribuíram significativamente para a classificação e para a formação de agrupamentos mais coerentes com as classes reais neste experimento.

## Tecnologias utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- UCI ML Repository (`ucimlrepo`)
- Jupyter Notebook

## Como executar

Clone este repositório e instale as dependências:

```bash
pip install -r requirements.txt
```

Em seguida, abra o notebook `Trabalho_ia_dermatology_final.ipynb` no Jupyter Notebook, Google Colab ou VS Code e execute as células.

**Observação:** é necessária uma conexão com a internet para carregar o dataset diretamente do UCI Machine Learning Repository.

## Observação

Este trabalho possui finalidade acadêmica e experimental. Os modelos não foram desenvolvidos ou validados para utilização em diagnósticos médicos.
