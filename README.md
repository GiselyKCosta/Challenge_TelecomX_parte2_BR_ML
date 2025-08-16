# Análise e Previsão de Evasão de Clientes em Telecomunicações

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-CB3B27?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4A85D6?style=for-the-badge&logo=seaborn&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=google-colab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)

## Sobre o Projeto

Este projeto foca na análise e modelagem preditiva para entender e prever a evasão de clientes (churn) em uma empresa de telecomunicações. O objetivo principal foi utilizar um conjunto de dados real para identificar os fatores que mais influenciam a decisão de um cliente de cancelar um serviço.

Através de uma abordagem de ponta a ponta, exploramos os dados, construímos e avaliamos modelos de Machine Learning, e geramos insights acionáveis que podem auxiliar na criação de estratégias de retenção eficazes.

## Objetivos Alcançados

* **Preparação de Dados:** Limpeza, codificação de variáveis categóricas com One-Hot Encoding e tratamento de valores ausentes.
* **Análise Exploratória:** Análise da proporção de evasão, visualização de correlações e relações entre variáveis através de matrizes de calor e boxplots.
* **Modelagem Preditiva:** Divisão dos dados em treino e teste, e treinamento de dois modelos de classificação: Regressão Logística e Random Forest.
* **Avaliação do Modelo:** Avaliação do desempenho dos modelos usando métricas como Acurácia, Matriz de Confusão e Relatório de Classificação (Precisão, Recall, F1-score).
* **Análise de Relevância:** Identificação das variáveis mais importantes para a previsão de evasão em cada modelo.

## Tecnologias Utilizadas

* **Python:** Linguagem de programação principal.
* **Pandas:** Para manipulação e análise de dados.
* **NumPy:** Para operações numéricas.
* **Matplotlib & Seaborn:** Para a criação de visualizações de dados.
* **Scikit-learn:** Para pré-processamento, modelagem e avaliação de Machine Learning.
* **Google Colab:** Ambiente de desenvolvimento para o notebook.

## Dataset

O projeto utilizou um conjunto de dados de clientes de telecomunicações, contendo informações sobre serviços contratados, dados demográficos, tempo de serviço, cobranças e status de evasão.

## Principais Insights e Descobertas

A análise detalhada e a modelagem preditiva revelaram os seguintes fatores-chave que influenciam a evasão de clientes:

* **Contrato Mensal:** O tipo de contrato de "mês a mês" foi consistentemente identificado como o principal fator de risco para a evasão.
* **Tempo de Serviço (`tenure`):** Existe uma forte relação inversa entre o tempo de serviço do cliente e a probabilidade de evasão. Clientes de longa data são muito menos propensos a sair.
* **Serviços e Pagamentos:** Clientes que utilizam serviço de **fibra óptica** e que pagam via **cheque eletrônico** apresentam uma maior tendência de evasão.
* **Desempenho dos Modelos:** Embora os modelos tenham alcançado uma acurácia razoável, eles demonstraram dificuldade em identificar a classe minoritária (evasão), evidenciado pelo baixo **Recall**. Isso sugere que o desequilíbrio de classes no conjunto de dados é o principal desafio a ser superado.
