# 📊 Análise de Evasão de Clientes - Telecom X - Parte 2

Este projeto foi desenvolvido como parte de um desafio de Data Science, com o objetivo de analisar dados de uma empresa fictícia de telecomunicações e identificar fatores que influenciam a evasão de clientes (churn).

## 🎯 Objetivo

Identificar padrões e variáveis que indicam maior propensão de cancelamento por parte dos clientes, gerando **insights estratégicos** que possam ser usados pela empresa para reduzir o churn.

---

## 🧰 Tecnologias e Ferramentas

- Python 3
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

---

## 🗂️ Estrutura do Projeto

- **Extração e Carga:** Importação do dataset com mais de 7.000 clientes.
- **Transformação e Tratamento:**
  - Normalização de colunas aninhadas.
  - Conversão de colunas categóricas.
  - Criação de variáveis como `Contas_Diarias`.
  - Remoção de colunas irrelevantes.
- **Análise Exploratória (EDA):**
  - Visualização da taxa de evasão.
  - Comparações entre variáveis numéricas e categóricas com a variável `Evasao`.
- **Modelagem Preditiva:**
  - Modelos utilizados: DummyClassifier, DecisionTreeClassifier, RandomForestClassifier, KNN.
  - Balanceamento de classes com SMOTE.
  - Avaliação com métricas como acurácia, precisão, recall e F1-score.
- **Relatório Final:**
  - Padrões relevantes encontrados.
  - Estratégias de retenção sugeridas.

## 📌 Principais Insights

- Cerca de **27% dos clientes cancelaram o serviço**, indicando um índice relevante de evasão.
- **Contratos mensais e cobranças mais altas** estão fortemente associados ao churn.
- Clientes com **menos tempo de contrato e sem serviços adicionais** evadem com maior frequência.
- Formas de pagamento como **boleto por correio** aparecem mais entre os evasores.
- A presença de serviços como **streaming, suporte técnico e proteção de dispositivo** está correlacionada com maior retenção.

---

## 📈 Desempenho dos Modelos

- **DummyClassifier**: Acurácia = 0,7348 (baseline simples para comparação).
- **Árvore de Decisão**: Acurácia = 0,7973 | Bom equilíbrio entre classes, mas recall da classe "1" (evasão) ficou em 0,60.
- **Random Forest**: Acurácia = 0,8200 | Alto recall para classe "0", mas recall mais baixo (0,51) para evasão.
- **KNN**: Acurácia = 0,7683 | Desempenho inferior ao Random Forest, sensível à dimensionalidade.

---

## 🔍 Fatores que Influenciam a Evasão

- **Tipo de Contrato**: Clientes com contrato mensal evadem mais.
- **Forma de Pagamento**: Boleto por correio está mais associado à evasão.
- **Serviços Adicionais**: Streaming, suporte técnico e proteção de dispositivo reduzem o churn.
- **Cobrança Mensal e Diária**: Valores elevados estão associados à evasão.
- **Tempo de Contrato**: Clientes com menos meses de contrato tendem a cancelar mais.

---

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/elsonandrade/challenge-3-alura.git
   ```
2. Execute o notebook:
   ```bash
   jupyter notebook Challenge_Telecom_X_Parte2_Elson.ipynb
   ```
3. Carregue o arquivo de dados:
   ```bash
   dados_tratados.csv
   ```
---

## 📈 Possíveis Extensões

- Aplicação de modelos adicionais como XGBoost ou LightGBM.
- Criação de dashboards interativos com Streamlit ou Power BI.
- Segmentação de clientes com base no risco de evasão.
- Implementação de alertas preditivos em tempo real.

---

## 👤 Autor

Projeto desenvolvido por **Elson Manoel de Andrade** como parte do desafio *Telecom X*.

[GitHub](https://github.com/elsonandrade) | [LinkedIn](https://www.linkedin.com/in/elson-manoel-andrade-99b8461a)

---
