# Inteligencia-Artificial---UMC
Repositorio para entregas de atividades do professor Fabiano Bezerra Menegidio dedicado ao armazenamento, organização e versionamento dos códigos, listas de exercícios, notebooks e projetos práticos desenvolvidos ao longo da disciplina de Inteligencia Artificial do 6° Periodo da faculdade UMC(Universidade de Mogi das Cruzes)

---

## 📁 Estrutura do Repositório

```text
.
├── README.md
├── Exercícios_Python_[Álison][D][6°].ipynb            # Notebook com lista prática de nivelamento / algoritmos
├── NumPy_SciPy_Pandas_Matplotlib.ipynb                # Lista de 80 exercícios das bibliotecas científicas
├── Salvando_a_Eleição_Norte_Americana_de_1936_com_DataScience.ipynb
├── IrisFabiano.ipynb                                  # Primeira classificação com SVM (Iris)
├── Iris_Classificacao_SVM.ipynb                       # Iris: SVM, GridSearch e modelos de árvore
├── Breast_Cancer_Wisconsin_Classificacao_SVM.ipynb    # Câncer de mama: SVM e modelos de árvore
├── Diabetes_Risk_Prediction_Classificacao_SVM.ipynb   # Risco de diabetes: SVM e modelos de árvore
├── PowerEfficiency.ipynb                              # Eficiência energética: regressão com SVR
├── SocialMediaImpact.ipynb                            # Impacto das redes sociais (em andamento)
├── AutoML_FLAML_vs_AutoSklearn_Iris.ipynb             # Comparação de ferramentas de AutoML
└── Notebook_Teste_Classificacao_Wine.ipynb            # Prática de classificação (Wine)
```
---

## 📚 Conteúdo Programático & Arquivos

### 1. `Exercícios_Python_[Álison][D][6°].ipynb`
Notebook desenvolvido no Google Colab contendo a resolução comentada de 50 exercícios de lógica de programação, algoritmos clássicos, estruturas de dados e manipulação numérica em Python.

#### Tópicos abordados no notebook:
- **Sintaxe Básica, Entrada/Saída & Tipos Primitivos:** Operações aritméticas, manipulação de inteiros (`int`), ponto flutuante (`float`) e formatação com `f-strings` (Exercícios 1 ao 5, 43, 49).
- **Estruturas Condicionais & Lógica Booleana:** Validação de par/ímpar, números primos, classificação de valores e validação formal de CPF com dígitos verificadores (Exercícios 6, 7, 18, 24, 25, 42, 45).
- **Estruturas de Repetição & Séries Numéricas:** Laços `for` e `while`, cálculo de Fatorial (iterativo e recursivo), Sequência de Fibonacci e FizzBuzz (Exercícios 5, 6, 9, 10, 29, 35, 37, 44).
- **Manipulação de Coleções (Listas, Tuplas, Dicionários, Sets):** Ordenação, busca, remoção de duplicatas com conjuntos, cálculo de estatísticas e frequências de ocorrência (Exercícios 11, 13, 14, 15, 17, 40, 41, 47, 48, 50).
- **Manipulação de Strings & Criptografia:** Inversão de texto, detecção de palíndromos e anagramas, contagem de caracteres/vogais/palavras e implementação de cifragem/decifragem com a **Cifra de César** (Exercícios 8, 12, 16, 22, 23, 27, 33, 34, 38, 50).
- **Algoritmos Clássicos e Jogos:** Implementação de busca binária, ordenação por bolha (*Bubble Sort*), ordenação por inserção (*Insertion Sort*), jogo de adivinhação, jogo de dados, jogo da forca e jogo da velha completo (Exercícios 19, 21, 30, 31, 32, 39).
- **Matrizes, Estatística & Visualização de Dados:** Operações com matrizes transpostas utilizando `numpy`, estatística descritiva (média e desvio padrão populacional) com `statistics` e geração de gráficos com `matplotlib` (Exercícios 20, 28, 46).

### 2. `NumPy_SciPy_Pandas_Matplotlib.ipynb`
Lista com 80 exercícios, 20 para cada biblioteca.

#### Tópicos abordados no notebook:
- **NumPy:** Criação e transformação de arrays e matrizes, normalização, correlação e estatísticas.
- **SciPy:** Integrais, equações diferenciais, raízes, otimização, interpolação, álgebra linear e transformada de Fourier.
- **Pandas:** Leitura e escrita de arquivos, filtros, valores nulos, agrupamentos, tabelas dinâmicas e junção de DataFrames.
- **Matplotlib:** Gráficos de linha, dispersão, barras, pizza, histograma, subplots e 3D.

### 3. `Salvando_a_Eleição_Norte_Americana_de_1936_com_DataScience.ipynb`
Análise da enquete da revista *Literary Digest* sobre a eleição americana de 1936, comparando a previsão com o resultado oficial de cada estado.

#### Tópicos abordados no notebook:
- **Tratamento de Dados:** Leitura e organização das planilhas de 1932 e 1936.
- **Análise do Viés:** Cálculo do erro da enquete por estado e sua relação com o viés de 1932.
- **Correção da Previsão:** Regressão linear e reponderação dos eleitores, comparadas pelo erro absoluto médio (MAE).

### 4. `IrisFabiano.ipynb`
Primeira classificação das espécies do dataset Iris com SVM.

#### Tópicos abordados no notebook:
- **Preparação dos Dados:** Remoção de nulos e do ID, divisão treino/teste e padronização com `StandardScaler`.
- **Modelo e Avaliação:** SVM com kernel RBF, acurácia, relatório de classificação e matriz de confusão.

### 5. `Iris_Classificacao_SVM.ipynb`
Versão ampliada da classificação do Iris, com otimização e comparação entre modelos.

#### Tópicos abordados no notebook:
- **SVM:** Treinamento e ajuste de hiperparâmetros com `GridSearchCV`.
- **Modelos de Árvore:** Árvore de Decisão, Floresta Aleatória e Boosting.
- **Comparação:** Matrizes de confusão e comparação final dos modelos.

### 6. `Breast_Cancer_Wisconsin_Classificacao_SVM.ipynb`
Classificação do dataset Breast Cancer Wisconsin (Diagnostic).

#### Tópicos abordados no notebook:
- **Análise Exploratória:** Limpeza das colunas, codificação do diagnóstico e gráficos.
- **SVM:** Kernels linear e RBF, teste de hiperparâmetros e `GridSearchCV`.
- **Modelos de Árvore:** Árvore de Decisão, Floresta Aleatória e Boosting, com comparação final.

### 7. `Diabetes_Risk_Prediction_Classificacao_SVM.ipynb`
Classificação do risco de diabetes em **Low**, **Moderate** ou **High** a partir de dados demográficos, hábitos de vida e exames clínicos.

#### Tópicos abordados no notebook:
- **Análise Exploratória:** Distribuição das classes, faixas clínicas, correlações e associação das variáveis com o risco.
- **Pré-processamento:** Imputação, codificação e padronização com `Pipeline` e `ColumnTransformer`.
- **SVM:** Kernels RBF e linear, com `GridSearchCV` e `RandomizedSearchCV`.
- **Interpretação e Comparação:** Importância das variáveis, modelo reduzido e comparação com modelos de árvore.

### 8. `PowerEfficiency.ipynb`
Previsão das cargas de aquecimento e de resfriamento de edificações com o dataset ENB2012.

#### Tópicos abordados no notebook:
- **Análise Exploratória:** Histogramas e matriz de correlação.
- **Regressão com SVM:** Um modelo `SVR` para cada carga, avaliados com R².

### 9. `SocialMediaImpact.ipynb` (em andamento)
Estudo do impacto das redes sociais na vida de estudantes. A análise exploratória está feita, e o treinamento da SVM ainda não foi concluído.

#### Tópicos abordados no notebook:
- **Coleta de Dados:** Download do dataset pelo `kagglehub`.
- **Análise Exploratória:** Tipos de dados, estatísticas e uso diário por nível acadêmico.

### 10. `AutoML_FLAML_vs_AutoSklearn_Iris.ipynb`
Comparação entre duas ferramentas de AutoML, FLAML e Auto-Sklearn, no dataset Iris.

#### Tópicos abordados no notebook:
- **Configuração:** Orçamento de tempo e ambiente separado com Python 3.9 para o Auto-Sklearn.
- **Busca de Modelos:** Histórico da busca, modelo escolhido pelo FLAML e ensemble do Auto-Sklearn.
- **Comparação:** Matrizes de confusão e relatório final.

### 11. `Notebook_Teste_Classificacao_Wine.ipynb`
Prática do fluxo completo de classificação com o Wine Dataset, em 10 questões.

#### Tópicos abordados no notebook:
- **Análise Exploratória:** Distribuição das classes, escalas e correlações.
- **Modelos:** KNN, Árvore de Decisão e Regressão Logística.
- **Avaliação:** Validação cruzada, matriz de confusão e efeito do valor de *k* no KNN.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

- **Linguagem:** [Python 3.x](https://www.python.org/)
- **Ambiente de Desenvolvimento:** [Google Colaboratory](https://colab.research.google.com/) / Jupyter Notebook
- **Bibliotecas Padrão:** `math`, `random`, `string`, `statistics`, `os`, `json`, `time`
- **Bibliotecas Externas:**
  - `numpy` (Manipulação e álgebra linear básica com arrays multidimensionais)
  - `matplotlib` (Geração de gráficos e visualização de dados)
  - `seaborn` (Gráficos estatísticos)
  - `pandas` (Manipulação e análise de dados em tabelas)
  - `scipy` (Computação científica e estatística)
  - `scikit-learn` (Modelos de Machine Learning, pré-processamento e métricas)
  - `kagglehub` (Download de datasets do Kaggle)
  - `flaml` e `auto-sklearn` (AutoML)

---

## 🚀 Como Executar os Notebooks

### Opção 1: Diretamente no Google Colab
1. Abra o [Google Colab](https://colab.research.google.com/).
2. Vá em **Arquivo** > **Abrir notebook** > selecione a aba **GitHub**.
3. Insira o link deste repositório e selecione o arquivo `.ipynb` desejado.

### Opção 2: Localmente (via Jupyter Notebook / VS Code)
1. Clone o repositório:
   ```bash
   git clone https://github.com/<seu-usuario>/<nome-do-repositorio>.git
   cd <nome-do-repositorio>
   ```
2. Crie e ative um ambiente virtual (recomendado):
   ```bash
   python -m venv venv
   # No Linux/macOS:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```
3. Instale as dependências necessárias:
   ```bash
   pip install numpy matplotlib seaborn pandas scipy scikit-learn openpyxl kagglehub jupyter
   ```
4. Inicie o Jupyter:
   ```bash
   jupyter notebook
   ```

> **Dados:** alguns notebooks leem arquivos que não estão neste repositório (como `Iris.csv`, `diabetes_risk.csv` e `ENB2012_data.csv`). Envie o arquivo para o ambiente e ajuste o caminho antes de executar. O notebook de AutoML instala as próprias dependências e foi feito para o Google Colab.
