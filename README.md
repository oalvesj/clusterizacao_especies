# Clusterização Hierárquica de Espécies

Projeto de aprendizado não supervisionado que aplica clusterização hierárquica a um conjunto de 600 espécies fictícias, investigando padrões de agrupamento a partir de características morfológicas, fisiológicas e comportamentais — simulando uma classificação taxonômica e relações evolutivas. Feito em Python com Pandas, scikit-learn e SciPy.

## Etapas

- Carregamento e exploração do dataset
- Preparação dos dados: one-hot encoding dos atributos categóricos (dieta, cobertura corporal, comportamento social) e padronização
- Construção do dendrograma (método de Ward), análogo a uma árvore filogenética
- Clusterização hierárquica (AgglomerativeClustering) com 10 clusters
- Avaliação com silhouette score e caracterização dos clusters pelo perfil médio dos atributos

## Resultados e análise

O dendrograma revela a estrutura de agrupamento em diferentes níveis: espécies mais parecidas se unem a distâncias menores. Cortando a árvore em 10 clusters (o mínimo recomendado), obtivemos grupos de tamanhos variados. O silhouette foi modesto (cerca de 0,11), o que é esperado em dados de alta dimensionalidade e com muitos atributos categóricos — nesse tipo de problema, o valor da clusterização hierárquica está mais na interpretação da estrutura do que em um índice de separação alto. O perfil médio de cada cluster permite caracterizar os grupos (por massa corporal, número de membros, longevidade, etc.), simulando a classificação taxonômica a partir de traços em comum.

## Tecnologias

- Python 3
- Pandas, NumPy, Matplotlib
- scikit-learn
- SciPy
- Jupyter Notebook

## Como rodar

1. Instale as dependências:

```bash
pip install pandas numpy matplotlib scikit-learn scipy notebook
```

2. Abra o notebook `clusterizacao_especies.ipynb`, selecione o kernel Python e execute todas as células.

O arquivo `species_dataset.csv` precisa estar na mesma pasta do notebook.
