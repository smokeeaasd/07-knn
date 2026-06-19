# K-Nearest Neighbors (KNN)

Projeto que reúne exercícios práticos e implementações do algoritmo **K-Nearest Neighbors (KNN)**, explorando a classificação em diferentes contextos como saúde, finanças e RH.

## Conteúdo

O repositório está organizado em notebooks de implementação e conjuntos de dados para exercícios:

* **Notebooks:**
    - **knn.ipynb**: Implementação base do algoritmo KNN, incluindo cálculo de distância euclidiana e visualização de vizinhança.
    - **exercicios_knn.ipynb**: Resolução de problemas práticos utilizando os datasets listados abaixo.
* **Datasets (.csv / .txt):**
    - **tumores.csv**: Classificação de tumores (Benigno vs. Maligno).
    - **knn_dataset_exercicio_1**: Dados de Renda e Gasto Mensal para classificação de perfil.
    - **knn_dataset_exercicio_2**: Dados de Idade e Dívida para análise de risco.
    - **knn_dataset_exercicio_3**: Análise de Horas de Treinamento e Projetos Entregues para determinar o Nível do funcionário.

## Tecnologias e Bibliotecas

* **Python 3**
* **NumPy**: Processamento de matrizes e cálculos matemáticos.
* **Matplotlib**: Geração de gráficos de dispersão e fronteiras de decisão.
* **Collections (Counter)**: Para votação de classes dos vizinhos.

## Tópicos Explorados

1.  **Cálculo de Distância Euclidiana**: Implementação da métrica fundamental para o funcionamento do KNN.
2.  **Influência do Hiperparâmetro $k$**: Como a escolha da quantidade de vizinhos afeta a suavidade da fronteira de decisão.
3.  **Análise de Atributos**: Discussão sobre como diferentes variáveis (como horas de treino ou dívida) impactam a classificação final.
4.  **Visualização de Dados**: Plotagem de pontos e círculos de vizinhança para tornar o modelo interpretável.

## Como utilizar

1. Clone o repositório:
   ```bash
   git clone https://github.com/smokeeaasd/knn.git
   ```
2. Instale as dependências:
   ```bash
   pip install numpy matplotlib
   ```
3. Execute o `exercicios_knn.ipynb` para ver as análises de desempenho de funcionários e perfis financeiros.


