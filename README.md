# Telecom X - Previsão de Churn

## 📌 Contexto

A Telecom X enfrenta um problema de evasão de clientes (churn). 
Compreender quais fatores estão associados ao cancelamento é fundamental para desenvolver estratégias de retenção.

## 🎯 Objetivo

Desenvolver modelos de Machine Learning capazes de prever a probabilidade de churn e identificar os principais fatores relacionados à evasão.

## 🔎 Etapas do Projeto

- Análise exploratória dos dados
- Remoção de colunas irrelevantes
- Análise de correlação
- Transformação de variáveis categóricas (One-Hot Encoding)
- Separação em treino e teste
- Treinamento de dois modelos:
  - Regressão Logística
  - Árvore de Decisão
- Avaliação com métricas (Accuracy, Precision, Recall e F1-score)
- Análise da importância das variáveis

## 🤖 Modelos Utilizados

Foram testados dois modelos:

- Regressão Logística
- Árvore de Decisão

A Regressão Logística apresentou melhor desempenho geral, sendo escolhida como modelo final.

## 📊 Principais Resultados

- Clientes com contratos de maior duração apresentam menor probabilidade de churn.
- Clientes com valores mensais mais altos apresentam maior risco de evasão.
- Serviços adicionais como suporte técnico e segurança online estão associados a maior retenção.

## 💡 Conclusão

O modelo desenvolvido permite identificar perfis de maior risco de cancelamento, auxiliando na tomada de decisões estratégicas para retenção de clientes.
