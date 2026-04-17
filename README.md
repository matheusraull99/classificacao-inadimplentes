# Classificação de Clientes Inadimplentes

Este projeto utiliza técnicas de aprendizado de máquina para identificar clientes inadimplentes em uma empresa de empréstimo de automóveis. O objetivo é automatizar e aumentar a precisão da detecção que antes era feita manualmente.

## 🚀 Tecnologias Utilizadas
* Python
* Jupyter Notebook
* Bibliotecas: Pandas, Scikit-learn, Imbalanced-learn (SMOTE/NearMiss)

## 📊 Metodologia
O projeto aborda as seguintes etapas de Ciência de Dados:
1. **Análise de Dados:** Exploração de métricas como `receita_cliente`, `anuidade_emprestimo` e scores de crédito.
2. **Treinamento de Modelo:** Utilização do algoritmo de **Árvore de Decisão** (`DecisionTreeClassifier`).
3. **Validação Cruzada:** Implementação de `KFold` e `StratifiedKFold` para garantir a generalização do modelo.
4. **Tratamento de Dados Desbalanceados:** Aplicação de técnicas de Oversampling (SMOTE) e Undersampling (NearMiss).
5. **Avaliação de Métricas:** Foco em Precisão, Recall, F1-Score e análise da Curva ROC.

## 📈 Resultados
O modelo foi avaliado buscando um equilíbrio entre a detecção de inadimplentes (recall) e a minimização de falsos positivos (precisão).
