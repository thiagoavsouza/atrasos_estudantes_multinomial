# Análise de Atrasos de Estudantes com Regressão Logística Multinomial

## Descrição do Projeto

Este projeto utiliza regressão logística multinomial para analisar o atraso de estudantes em aulas, considerando fatores como quantidade de semáforos no trajeto e distância percorrida.

## Objetivo

Investigar e prever a probabilidade de um estudante chegar atrasado à primeira ou segunda aula com base nas variáveis de deslocamento.

## Dataset

O conjunto de dados contém 100 observações e 4 colunas, incluindo informações sobre atraso (`não atrasou`, `atrasou 1ª aula`, `atrasou 2ª aula`), número de semáforos e distância percorrida em km.

## Etapas do Projeto

1. **Análise Descritiva:** exploração inicial dos dados, estatísticas básicas e visualizações.
2. **Tratamento de Dados:** identificação e tratamento de valores nulos, conversão de tipos e preparação para modelagem.
3. **Modelagem:** estimação do modelo de regressão logística multinomial usando `statsmodels`.
4. **Avaliação do Modelo:** verificação da significância das variáveis, cálculo de acurácia e análise de matriz de confusão.
5. **Interpretação:** análise dos coeficientes, odds ratios e efeitos das variáveis explicativas sobre o atraso.

## Conclusão

O modelo apresentou bom ajuste aos dados, com todas as variáveis significativas e acurácia de 0,89, indicando que quantidade de semáforos e distância percorrida influenciam significativamente a probabilidade de atraso em cada aula.

## Principais Bibliotecas Utilizadas

* pandas
* numpy
* seaborn
* matplotlib
* statsmodels
* scipy
* plotly

---

## Contato

E-mail: [thiago.a.v.souza@gmail.com](mailto:thiago.a.v.souza@gmail.com)
LinkedIn: [https://www.linkedin.com/in/thiagoavsouza/](https://www.linkedin.com/in/thiagoavsouza/)
