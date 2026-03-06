# Predição de Score de Crédito com Inteligência Artificial

Este projeto foi desenvolvido para automatizar a classificação do Score de Crédito de clientes de um banco. A partir de dados históricos, treinamos modelos de Inteligência Artificial capazes de analisar o perfil do cliente e definir automaticamente se seu score é "Ruim", "Ok" ou "Bom".

## 📋 Como funciona?
O processo de predição segue etapas de pré-processamento de dados e treinamento de modelos:

1. **Análise Exploratória:** Tratamento de dados brutos (`clientes.csv`).
2. **Codificação:** Transformação de dados categóricos (como profissão e comportamento de pagamento) em valores numéricos que o computador entende.
3. **Treinamento:** Utilização de modelos (Random Forest e KNN) para aprender os padrões.
4. **Predição:** Aplicação dos modelos nos novos dados (`novos_clientes.csv`).


## 🛠️ Tecnologias Utilizadas

* **Python**
* **Pandas**: Manipulação da base de dados.
* **Scikit-Learn**: Biblioteca de Machine Learning para criação e teste dos modelos.

## 🚀 Como Executar

1. **Pré-requisitos:**
   - Instale as bibliotecas necessárias: `pip install pandas scikit-learn`.
   - Mantenha os arquivos `clientes.csv` e `novos_clientes.csv` na mesma pasta do notebook.

2. **Execução:**
   - Abra o arquivo `analise_score_credito.ipynb` (ou o renomeie para `main.ipynb` para facilitar).
   - Execute as células para realizar o tratamento dos dados, o treinamento dos modelos e a predição final.

## 🧠 Insights Obtidos
Durante o desenvolvimento, observou-se que o modelo de **Random Forest** apresentou uma eficácia superior na classificação em comparação ao modelo KNN. Este projeto demonstra a importância do pré-processamento de dados (Encoder) antes da aplicação de modelos de IA.

## 👤 Autor

* **[klinger felix xavier santana]**
    * [www.linkedin.com/in/klinger-santana-8357723a8/]
    * [Github.com/santana-x5]