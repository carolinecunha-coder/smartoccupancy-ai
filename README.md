# SmartOccupancy AI
### Inteligência Preditiva para Eficiência Energética

**Projeto Avaliativo — SCTEC Aperfeiçoar**

## 1. Sobre o projeto

O **SmartOccupancy AI** é um projeto de aprendizagem de máquina desenvolvido para identificar ambientes ocupados e desocupados a partir de dados de sensores ambientais.

A proposta é utilizar informações como temperatura, umidade, luminosidade e concentração de CO₂ para classificar a condição de ocupação de um ambiente. Essa identificação pode contribuir para soluções inteligentes de automação predial, apoiando decisões relacionadas ao funcionamento de sistemas de iluminação e climatização e à eficiência energética.

## 2. Objetivo

Desenvolver e avaliar modelos de classificação capazes de identificar a ocupação de ambientes com base em variáveis ambientais.

A variável-alvo utilizada é `Occupancy`:

- `0` — Ambiente desocupado.
- `1` — Ambiente ocupado.

Foram avaliados dois algoritmos de classificação: K-Nearest Neighbors (KNN) e Árvore de Decisão.

## 3. Base de dados

O projeto utiliza o **Occupancy Detection Dataset**, composto por registros de sensores ambientais.

A base utilizada no notebook contém 20.560 registros e as seguintes variáveis:

| Variável | Descrição |
|---|---|
| `date` | Data e horário do registro |
| `Temperature` | Temperatura |
| `Humidity` | Umidade |
| `Light` | Luminosidade |
| `CO2` | Concentração de dióxido de carbono |
| `HumidityRatio` | Razão de umidade |
| `Occupancy` | Condição de ocupação do ambiente |

**Acesso aos dados:** [Abrir pasta da base de dados no Google Drive](https://drive.google.com/drive/folders/1smRISvWXPVRgpe3Hvj44j1KO5_ftJPT0?usp=sharing).

### Disponibilização dos dados para execução

O arquivo compactado utilizado pelo notebook é `occupancy_completo.zip`. Ele não é armazenado no repositório GitHub: deve ser obtido pela pasta disponibilizada acima e colocado na raiz do Google Drive da conta utilizada no Google Colab.

O notebook espera encontrar o arquivo neste caminho:

`/content/drive/MyDrive/occupancy_completo.zip`

Após a extração, o arquivo CSV esperado é:

`/content/occupancy_completo.csv`

Esses caminhos correspondem ao procedimento de carregamento implementado no notebook.

## 4. Tecnologias e bibliotecas

O projeto foi desenvolvido em Python, utilizando Google Colab e Jupyter Notebook.

Principais bibliotecas utilizadas:

- **Pandas:** leitura, organização e manipulação dos dados.
- **Matplotlib:** construção de visualizações.
- **Seaborn:** análise exploratória e visualização estatística.
- **Scikit-learn:** preparação dos dados, treinamento e avaliação dos modelos.
- **Zipfile:** extração do arquivo compactado.
- **OS:** verificação de arquivos e diretórios.

## 5. Etapas do desenvolvimento

O notebook `SmartOccupancy_AI_Final.ipynb` organiza o desenvolvimento nas seguintes etapas:

1. **Análise exploratória dos dados (EDA):** inspeção da estrutura, estatísticas descritivas, distribuição da variável-alvo, histogramas, correlação de Pearson e comparação das variáveis ambientais por ocupação.
2. **Qualidade e preparação dos dados:** verificação de valores ausentes e registros duplicados, além da conversão da variável temporal.
3. **Engenharia de atributos:** criação da variável `indice_calor_umidade`, calculada pela multiplicação de `Temperature` por `Humidity`.
4. **Separação dos dados:** divisão em conjuntos de treinamento (80%) e teste (20%), com estratificação da variável-alvo e `random_state=42`.
5. **Padronização:** aplicação de `StandardScaler` ao KNN, ajustado exclusivamente com os dados de treinamento.
6. **Treinamento e comparação:** avaliação de diferentes configurações de KNN e Árvore de Decisão.
7. **Avaliação dos modelos:** análise das matrizes de confusão e das métricas de acurácia, precisão, recall e F1-score.
8. **Seleção do modelo:** comparação dos resultados e escolha do algoritmo com melhor desempenho geral.

## 6. Como executar o projeto

### Requisitos

- Conta Google com acesso ao Google Drive.
- Acesso ao Google Colab.
- Acesso ao repositório público no GitHub.
- Arquivo `occupancy_completo.zip`, obtido pela pasta de dados indicada na seção 3.

### Instalação das dependências

O arquivo `requirements.txt` contém as bibliotecas externas utilizadas no projeto.

Para instalar as dependências em um ambiente Python, execute:

```bash
pip install -r requirements.txt
```

### Procedimento de execução

**1. Obter o notebook**

Acesse o repositório:

https://github.com/carolinecunha-coder/smartoccupancy-ai

Abra o arquivo `SmartOccupancy_AI_Final.ipynb`.

**2. Abrir no Google Colab**

Baixe o notebook ou abra-o no Google Colab utilizando a opção de abertura de notebooks pelo GitHub.

**3. Preparar a base de dados**

- Acesse a pasta de dados indicada na seção 3.
- Obtenha o arquivo `occupancy_completo.zip`.
- Faça o upload do arquivo para a raiz do seu Google Drive, dentro de `Meu Drive` (`MyDrive`).

**4. Montar o Google Drive**

No Google Colab, monte o Google Drive pela opção de montagem disponível na interface do ambiente. Autorize o acesso à conta utilizada.

O arquivo compactado deverá estar disponível no caminho:

`/content/drive/MyDrive/occupancy_completo.zip`

**5. Executar o notebook**

Execute as células na ordem apresentada.

A primeira etapa extrai o arquivo compactado para `/content/`. Em seguida, o notebook carrega o arquivo `occupancy_completo.csv` e realiza as etapas de análise exploratória, preparação dos dados, engenharia de atributos, treinamento e avaliação dos modelos.

## 7. Resultados

Foram avaliadas diferentes configurações dos algoritmos K-Nearest Neighbors (KNN) e Árvore de Decisão.

As melhores configurações identificadas foram:

- KNN: `K = 3`.
- Árvore de Decisão: `max_depth = 3`.

### Comparação dos resultados no conjunto de teste

| Métrica | KNN (K=3) | Árvore de Decisão |
|---|---:|---:|
| Acurácia | 99,27% | 98,83% |
| Precisão | 98,32% | 96,21% |
| Recall | 98,53% | 98,84% |
| F1-score | 98,42% | 97,51% |

O KNN apresentou o melhor desempenho geral, com resultados superiores em acurácia, precisão e F1-score. A Árvore de Decisão apresentou recall ligeiramente superior.

Com base no conjunto das métricas avaliadas, o KNN com três vizinhos foi selecionado como o modelo de melhor desempenho neste experimento.

## 8. Conclusão

O desenvolvimento do SmartOccupancy AI demonstrou como técnicas de aprendizagem de máquina podem ser aplicadas à identificação de padrões de ocupação a partir de variáveis ambientais.

A comparação entre os algoritmos permitiu avaliar diferentes abordagens de classificação e identificar o KNN como o modelo de melhor desempenho geral entre as configurações testadas.

A solução apresenta potencial para apoiar iniciativas de automação predial e eficiência energética. Entretanto, sua utilização em ambientes reais exige validações adicionais com novos dados, diferentes condições de operação e acompanhamento contínuo do desempenho do modelo.

## 9. Estrutura do repositório

```text
smartoccupancy-ai/
│
├── SmartOccupancy_AI_Final.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

**Descrição dos arquivos:**

- `SmartOccupancy_AI_Final.ipynb`: notebook com as etapas de análise exploratória, preparação dos dados, engenharia de atributos, treinamento e avaliação dos modelos.
- `README.md`: documentação do projeto, tecnologias utilizadas, acesso aos dados e instruções de execução.
- `requirements.txt`: relação das bibliotecas externas necessárias para executar o projeto.
- `.gitignore`: definição dos arquivos e diretórios que não devem ser incluídos no controle de versão.

A base de dados é obtida separadamente pelo link disponibilizado na seção 3, conforme o procedimento de execução.

## 10. Melhorias futuras

Como possibilidades de evolução do projeto, destacam-se:

- Testar outros algoritmos de classificação.
- Avaliar técnicas de balanceamento das classes.
- Investigar a importância das variáveis preditoras.
- Realizar validação cruzada e ajustes de hiperparâmetros.
- Avaliar o modelo com dados de novos ambientes e períodos.
- Desenvolver uma aplicação para disponibilizar as previsões de ocupação.

## 11. Repositório e apresentação

**Repositório GitHub:**  
https://github.com/carolinecunha-coder/smartoccupancy-ai

**Notebook:** `SmartOccupancy_AI_Final.ipynb`

**Vídeo de apresentação:**  
[https://drive.google.com/file/d/1JWiE73p-o512347o0rS-YYXjspIBOder/view?usp=sharing]
