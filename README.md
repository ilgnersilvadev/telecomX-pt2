# 📊 Análise de Evasão de Clientes - Telecom X (Parte 2)

Análise de dados de uma operadora fictícia de telecomunicações para identificar fatores que levam ao cancelamento de clientes (churn).

---

## 🎯 Objetivo

Descobrir padrões e variáveis que indicam maior risco de evasão, gerando **insights estratégicos** para reduzir o churn.

---

## 🧰 Tecnologias

- Python 3  
- Pandas, Matplotlib, Seaborn  
- Scikit-learn, Imbalanced-learn  
- Jupyter Notebook

---

## 🗂️ Etapas do Projeto

- **Importação dos Dados**: Dataset com 7.000+ clientes.  
- **Tratamento e Transformação**:
  - Normalização e conversão de colunas.
  - Criação de variáveis derivadas.
  - Remoção de dados irrelevantes.  
- **Análise Exploratória (EDA)**:
  - Visualização de churn e comparação com variáveis-chave.  
- **Modelagem**:
  - Modelos: Dummy, Árvore de Decisão, Random Forest, KNN.
  - Balanceamento com SMOTE.
  - Avaliação com acurácia, precisão, recall e F1-score.  
- **Conclusões**:
  - Identificação de padrões e sugestões de retenção.

---

## 📌 Insights Relevantes

- **27% dos clientes cancelaram** o serviço.  
- **Contrato mensal** e **cobrança alta** aumentam o churn.  
- **Clientes com pouco tempo de contrato** e **sem serviços extras** têm maior risco.  
- **Pagamento via boleto** é comum entre os evasores.  
- Serviços como **streaming e suporte técnico** reduzem a evasão.

---

## 📈 Desempenho dos Modelos

| Modelo            | Acurácia | Recall (evasão) |
|-------------------|----------|-----------------|
| DummyClassifier   | 0,7348   | -               |
| Árvore de Decisão | 0,7973   | 0,60            |
| Random Forest     | 0,8200   | 0,51            |
| KNN               | 0,7683   | -               |

---

## 🔍 Principais Fatores de Evasão

- **Tipo de contrato**: Mensal tem maior churn.  
- **Forma de pagamento**: Boleto = maior evasão.  
- **Serviços adicionais**: Streaming, suporte e proteção ajudam a reter.  
- **Cobrança alta**: Mais propensa à evasão.  
- **Tempo de contrato**: Quanto menor, maior o risco.