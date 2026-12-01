**Idioma:** [English](README.md) | Português

# QUALIDADE DIMENSIONAL INDUSTRIAL — CLASSIFICAÇÃO BASEADA EM SENSORES

## 1. VISÃO GERAL DO PROJETO

Este projeto explora a aplicação de Ciência de Dados e Machine Learning na análise da qualidade dimensional de produtos industriais.

Utilizando dados de 129 sensores industriais, o projeto investiga padrões associados aos resultados dimensionais e desenvolve um modelo de classificação para apoiar análises de qualidade e avaliações de risco.

A solução foi desenvolvida como um Produto Mínimo Viável (MVP) analítico, conectando técnicas de Machine Learning à tomada de decisão industrial e à melhoria contínua dos processos.

## 2. PROBLEMA DE NEGÓCIO

No processo de fabricação, os resultados das medições dimensionais ficam disponíveis somente 80 minutos após a produção.

Esse atraso dificulta a identificação antecipada de condições potencialmente desfavoráveis pelas equipes de qualidade e produção.

O projeto investiga se os dados dos sensores industriais podem fornecer informações úteis antes da disponibilidade dos resultados da inspeção dimensional.

### Público-alvo

Garantia da Qualidade:

- Investigação de processos industriais.
- Priorização de inspeções.
- Investigação de desvios.
- Melhoria contínua dos processos.

Gestão e Diretoria de Produção:

- Acompanhamento de indicadores de qualidade.
- Avaliação de riscos produtivos.
- Apoio à tomada de decisões gerenciais.
- Decisões fundamentadas em dados, em conjunto com a área da Qualidade.

## 3. OBJETIVOS DO PROJETO

- Analisar dados de sensores industriais e medições dimensionais.
- Tratar a defasagem temporal entre a produção e a inspeção dimensional.
- Desenvolver e comparar modelos de classificação.
- Identificar os sensores mais relevantes para as previsões.
- Apoiar a priorização de investigações técnicas.
- Estabelecer uma base para futuras soluções de monitoramento industrial.

## 4. DESCRIÇÃO DO CONJUNTO DE DADOS

Características do dataset:

- Quantidade de sensores: 129.
- Identificação dos sensores: v1 até v129.
- Frequência de coleta: 10 minutos.
- Defasagem da medição dimensional: 80 minutos.
- Formato do arquivo: Parquet.
- Tipo de modelagem: classificação binária.

A variável dimensional foi alinhada temporalmente por meio de um deslocamento de oito registros, considerando o intervalo de coleta de 10 minutos.

### Engenharia da variável-alvo

Os resultados dimensionais foram segmentados utilizando quartis:

- OK: 25% inferiores da distribuição dimensional.
- REINSPECT: 50% intermediários da distribuição.
- NOT_OK: 25% superiores da distribuição dimensional.

Somente as classes OK e NOT_OK foram utilizadas no treinamento e na avaliação dos modelos.

IMPORTANTE: essas classes representam agrupamentos estatísticos do conjunto de dados, e não limites oficiais de aprovação ou reprovação industrial.

## 5. METODOLOGIA

O fluxo de trabalho foi desenvolvido nas seguintes etapas:

1. Carregamento e inspeção estrutural dos dados.
2. Análise de valores ausentes e preparação dos dados.
3. Preparação dos registros temporais.
4. Alinhamento temporal da variável dimensional.
5. Análise Exploratória de Dados (EDA).
6. Engenharia da variável-alvo.
7. Seleção das variáveis e preparação do dataset.
8. Separação dos conjuntos de treinamento e teste.
9. Treinamento do modelo baseline.
10. Treinamento e avaliação do Random Forest.
11. Análise de importância das variáveis.
12. Análise de Pareto.
13. Exportação do modelo final.

### Modelos de Machine Learning

Regressão Logística — Modelo Baseline

Utilizada como referência inicial para avaliação do desempenho da classificação.

Random Forest — Modelo Final

Selecionado por sua capacidade de identificar padrões não lineares e interações entre as variáveis dos sensores industriais.

Configuração do modelo:

```python
rf = RandomForestClassifier(
    n_estimators=300,
    random_state=42,
    n_jobs=-1
)
```

## 6. RESULTADOS DOS MODELOS

Os modelos foram avaliados utilizando um conjunto de teste composto por 143 observações.

| Métrica | Regressão Logística | Random Forest |
|---|---:|---:|
| Acurácia | 61% | 61% |
| Recall NOT_OK | 49% | 72% |
| ROC-AUC | 0,667 | 0,721 |
| Macro F1-score | 0,60 | 0,60 |

### Relatório de classificação do Random Forest

| Classe | Precisão | Recall | F1-score | Observações |
|---|---:|---:|---:|---:|
| NOT_OK | 0,59 | 0,72 | 0,65 | 72 |
| OK | 0,64 | 0,49 | 0,56 | 71 |

Embora os dois modelos tenham apresentado acurácia semelhante, o Random Forest demonstrou maior capacidade de diferenciação entre as classes e maior Recall para o grupo NOT_OK.

O modelo identificou corretamente aproximadamente 72% das observações pertencentes à classe NOT_OK no conjunto de teste.

Os resultados indicam potencial para apoiar análises de qualidade e priorização de inspeções. Entretanto, ainda são necessários aprimoramentos e validação operacional.

## 7. IMPORTÂNCIA DOS SENSORES E ANÁLISE DE PARETO

A importância das variáveis do Random Forest foi utilizada para investigar a contribuição relativa dos sensores industriais para as previsões do modelo.

A análise de Pareto demonstrou que aproximadamente 45% dos sensores concentram 80% da importância total atribuída pelo modelo.

Esse resultado fornece um ponto de partida analítico para a priorização de investigações técnicas.

### Interpretação para o negócio

Em vez de investigar os 129 sensores com a mesma intensidade, as equipes de qualidade e produção podem direcionar inicialmente seus esforços para as variáveis identificadas como mais relevantes pelo modelo.

Benefícios potenciais:

- Investigações técnicas mais direcionadas.
- Melhor priorização dos recursos analíticos.
- Apoio às iniciativas de melhoria contínua.
- Maior integração entre as áreas de qualidade e produção.
- Apoio à tomada de decisões fundamentadas em dados.

A importância das variáveis não comprova relações de causa e efeito e não justifica a retirada de sensores do processo produtivo sem validação de engenharia.

## 8. VALOR PARA O NEGÓCIO

O MVP proposto busca conectar dados industriais à tomada de decisões estratégicas e operacionais.

Possíveis aplicações:

- Avaliação antecipada de condições produtivas desfavoráveis.
- Priorização de inspeções dimensionais.
- Investigação de desvios de processo.
- Apoio à melhoria contínua.
- Gestão da qualidade orientada por dados.
- Direcionamento de esforços de investigação técnica.

Esses benefícios representam aplicações potenciais da solução, e não melhorias operacionais já mensuradas.

Nesta etapa, não foram quantificadas economias financeiras ou reduções de defeitos industriais.

## 9. LIMITAÇÕES DO PROJETO

A solução atual representa um protótipo analítico e ainda não foi validada em um ambiente industrial real de operação.

Principais limitações:

- Desempenho moderado de classificação.
- Aproximadamente 28% das observações NOT_OK não foram identificadas pelo modelo.
- Classes definidas estatisticamente por quartis, e não por especificações oficiais de engenharia.
- Exclusão da classe REINSPECT do treinamento e da avaliação.
- A importância das variáveis não implica causalidade.
- A Regressão Logística apresentou um aviso de convergência.
- Necessidade de validação temporal adicional.
- Necessidade de auditoria do pré-processamento para investigar possíveis riscos de vazamento de dados (Data Leakage).

O modelo não deve ser utilizado para descarte automático de produtos ou interrupção da produção sem validação técnica e operacional adicional.

## 10. ESTRUTURA DO REPOSITÓRIO

```text
xyz_quality_case/
│
├── data/
│   └── case.parquet
│
├── notebook_case_industry.ipynb
├── model_classifier.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

Descrição dos arquivos:

- data/case.parquet: conjunto de dados industriais.
- notebook_case_industry.ipynb: notebook principal contendo as análises e a modelagem.
- model_classifier.pkl: modelo Random Forest treinado e exportado.
- requirements.txt: dependências necessárias para execução.
- README.md: documentação principal do projeto.
- .gitignore: configuração dos arquivos que não devem ser enviados ao GitHub.

O dataset e o modelo treinado poderão ser excluídos do repositório público por questões de confidencialidade ou restrições de distribuição.

O modelo poderá ser gerado novamente mediante a execução do notebook com o dataset autorizado.

## 11. INSTALAÇÃO E EXECUÇÃO

### Pré-requisitos

- Python 3.12.
- Jupyter Notebook ou Visual Studio Code.
- Acesso autorizado ao conjunto de dados industriais.

### Etapa 1 — Criar um ambiente virtual

```bash
python -m venv .venv
```

Ativação no Windows — PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Ativação no Windows — Prompt de Comando:

```bash
.venv\Scripts\activate.bat
```

Ativação no Linux ou macOS:

```bash
source .venv/bin/activate
```

### Etapa 2 — Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

Alternativamente, as bibliotecas podem ser instaladas manualmente:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib pyarrow jupyter
```

### Etapa 3 — Preparar o dataset

O arquivo autorizado deverá ser disponibilizado no seguinte caminho:

```text
data/case.parquet
```

O notebook utiliza esse caminho relativo para realizar o carregamento dos dados.

### Etapa 4 — Executar o notebook

A partir da pasta principal do projeto, execute:

```bash
jupyter notebook
```

Abra o arquivo:

```text
notebook_case_industry.ipynb
```

Execute todas as células sequencialmente.

Também é possível executar o notebook diretamente no Visual Studio Code, selecionando o ambiente Python adequado.

## 12. EXPORTAÇÃO DO MODELO

O modelo final Random Forest é exportado no seguinte arquivo:

```text
model_classifier.pkl
```

Após a execução do notebook, o modelo poderá ser carregado utilizando:

```python
import joblib

# Load the trained classifier
model = joblib.load("model_classifier.pkl")

# Generate class probabilities
predictions = model.predict_proba(X_test.head(5))

print(predictions)
```

Esse exemplo pressupõe que a variável X_test já tenha sido criada durante a execução do notebook.

Novos dados utilizados para previsão deverão respeitar a mesma estrutura de variáveis, ordem das colunas e procedimentos de pré-processamento empregados durante o treinamento.

Arquivos de modelos serializados devem ser carregados somente quando provenientes de fontes confiáveis.

## 13. MELHORIAS FUTURAS

As seguintes melhorias são propostas para futuras versões do projeto:

- Aprimoramento do pré-processamento dos dados.
- Melhoria do desempenho dos modelos.
- Implementação de pipelines de Machine Learning.
- Otimização de hiperparâmetros.
- Validação temporal utilizando novos dados industriais.
- Avaliação de limiares de classificação conforme os riscos industriais.
- Desenvolvimento de uma interface Streamlit para previsões em lote.
- Implementação de um banco de dados SQLite.
- Armazenamento do histórico de previsões.
- Comparação entre previsões e resultados dimensionais reais.
- Desenvolvimento de dashboards de monitoramento.
- Implementação de alertas de risco.
- Validação da solução com especialistas das áreas de qualidade e produção.

### Arquitetura futura proposta

```text
Dados dos sensores industriais
              |
              v
Validação e preparação dos dados
              |
              v
Modelo de Machine Learning
              |
              v
Banco de dados e histórico de previsões
              |
              v
Dashboard de monitoramento
              |
              v
Alertas de risco e apoio à decisão
```

Essa arquitetura representa uma proposta de evolução futura, não uma solução integralmente implementada.

## 14. TECNOLOGIAS UTILIZADAS

- Python.
- Pandas.
- NumPy.
- Matplotlib.
- Seaborn.
- Scikit-learn.
- Joblib.
- PyArrow.
- Jupyter Notebook.
- Visual Studio Code.

## 15. CONTEXTO ACADÊMICO

Projeto desenvolvido como estudo de caso de Ciência de Dados aplicada à indústria e utilizado na apresentação acadêmica do MBA em Big Data e Inteligência Competitiva da Faculdade Descomplica.

## 16. CONCLUSÃO

Este projeto demonstra como técnicas de Machine Learning e análise de sensores industriais podem contribuir para a avaliação da qualidade dimensional e para o direcionamento de investigações técnicas.

Embora o modelo atual apresente limitações e necessite de aprimoramentos, o fluxo analítico desenvolvido estabelece uma base para futuras aplicações de monitoramento industrial e apoio à tomada de decisão.

O principal diferencial da proposta está na integração entre Ciência de Dados, qualidade industrial e inteligência de negócios.

OBJETIVO FINAL:

Transformar dados industriais em informações úteis para decisões de qualidade mais fundamentadas.