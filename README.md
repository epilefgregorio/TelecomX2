# 📊 Predição de Evasão de Clientes - TelecomX  

Este projeto tem como objetivo **prever a evasão de clientes (churn)** em uma empresa fictícia de telecomunicações, a **TelecomX**, utilizando técnicas de **análise de dados** e **modelagem preditiva em machine learning**.  

O estudo foi realizado em **Google Colab**, seguindo as principais etapas de um pipeline de ciência de dados.  

---

## 🚀 Estrutura do Projeto  

### 🔹 1. Preparação dos Dados  
- Remoção de colunas irrelevantes (ex: IDs únicos).  
- Transformação de variáveis categóricas em numéricas via **One-Hot Encoding**.  
- Análise de **balanceamento das classes** (clientes que permaneceram × evadiram).  
- Avaliação da necessidade de **normalização/padronização**.  

### 🔹 2. Correlação e Seleção de Variáveis  
- Construção da **matriz de correlação** para variáveis numéricas.  
- Análises direcionadas de variáveis-chave:  
  - **Tempo de contrato × Evasão**  
  - **Total gasto × Evasão**  
- Visualização com **boxplots** e **scatter plots**.  

### 🔹 3. Modelagem Preditiva  
- Separação dos dados em **treino (70%)** e **teste (30%)**.  
- Construção de modelos:  
  - **Regressão Logística (com normalização)**  
  - **Random Forest (sem normalização)**  
- Justificativa da escolha de cada modelo conforme sensibilidade à escala dos dados.  

### 🔹 4. Avaliação dos Modelos  
Métricas utilizadas:  
- **Acurácia**  
- **Precisão**  
- **Recall**  
- **F1-score**  
- **Matriz de Confusão**  

Comparação crítica entre os modelos:  
- Melhor desempenho: **Random Forest**  
- Maior interpretabilidade: **Regressão Logística**  

### 🔹 5. Interpretação e Conclusões  
- Análise de **importância das variáveis**:  
  - **Tempo de contrato (tenure)**  
  - **Total gasto (TotalCharges)**  
  - **Tipo de contrato**  
  - **Serviços adicionais**  
- Estratégias de retenção propostas:  
  - Programa de **onboarding** para novos clientes.  
  - Incentivos para **contratos de longo prazo**.  
  - **Cross-selling** de serviços adicionais.  
  - Monitoramento de clientes com **baixo ticket médio**.  

---

## 📈 Principais Resultados  

- Clientes com **contratos mensais** e **baixo tempo de permanência** apresentam maior risco de evasão.  
- O **Random Forest** foi o modelo com melhor performance geral.  
- Estratégias focadas nos **primeiros meses do cliente** e na **expansão do portfólio de serviços** podem reduzir significativamente o churn.  

---

## 🛠️ Tecnologias Utilizadas  

- **Python 3.10+**  
- **Pandas, NumPy** – manipulação de dados  
- **Matplotlib, Seaborn** – visualização  
- **Scikit-Learn** – modelagem e métricas  
- **Google Colab** – ambiente de execução  

---

## 📂 Estrutura do Repositório  

├── TelecomX_BR.ipynb # Notebook com todo o pipeline do projeto
├── TelecomX_Data.json # Base de dados utilizada
├── README.md # Documentação do projeto

yaml
Copiar
Editar

---

## 👥 Autores  

Projeto desenvolvido como parte de estudo em **Ciência de Dados e Machine Learning**.  
