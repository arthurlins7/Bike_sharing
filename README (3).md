# 🚲 Bike Sharing — Análise Exploratória e Modelagem Preditiva

> Projeto desenvolvido durante o **Bootcamp de Ciência de Dados — Atlântico Avanti**

---

## 📋 Descrição do Projeto

Este projeto realiza uma análise exploratória completa e a modelagem preditiva de um dataset de aluguel de bicicletas do sistema **Capital Bikeshare** de Washington, D.C., com registros históricos de **2011 e 2012**.

O objetivo principal é entender os fatores que influenciam a demanda diária por bicicletas (clima, sazonalidade, perfil de usuário) e construir modelos capazes de **prever o total de aluguéis diários (`cnt`)**.

---

## 📦 Dataset

- **Fonte:** [bike-sharing-day.csv](https://raw.githubusercontent.com/omadson/datasets/main/datasets/bike-sharing-day.csv)
- **Registros:** 731 dias (2011–2012)
- **Variável alvo:** `cnt` — total de bicicletas alugadas por dia

### Dicionário de Dados

| Variável | Descrição | Tipo |
|---|---|---|
| `instant` | Índice do registro | Qualitativa Ordinal |
| `dteday` | Data do aluguel | Qualitativa Ordinal |
| `season` | Estação do ano (1: Inverno, 2: Primavera, 3: Verão, 4: Outono) | Qualitativa Ordinal |
| `yr` | Ano (0: 2011, 1: 2012) | Qualitativa Nominal |
| `mnth` | Mês (1 a 12) | Qualitativa Ordinal |
| `holiday` | Feriado (0: Não, 1: Sim) | Qualitativa Nominal |
| `weekday` | Dia da semana (0 a 6) | Qualitativa Ordinal |
| `workingday` | Dia útil (1: Sim, 0: Não) | Qualitativa Nominal |
| `weathersit` | Condição do tempo (1: Limpo → 4: Chuva Forte/Neve) | Qualitativa Ordinal |
| `temp` | Temperatura normalizada (°C) | Quantitativa Contínua |
| `atemp` | Sensação térmica normalizada (°C) | Quantitativa Contínua |
| `hum` | Umidade relativa normalizada | Quantitativa Contínua |
| `windspeed` | Velocidade do vento normalizada | Quantitativa Contínua |
| `casual` | Usuários casuais (não registrados) | Quantitativa Discreta |
| `registered` | Usuários registrados (assinantes) | Quantitativa Discreta |
| `cnt` | **Total de aluguéis — variável alvo** | **Quantitativa Discreta** |

---

## 🗂️ Estrutura do Notebook

```
1. Carregamento e descrição dos dados
2. Análise Univariada
   ├── Frequência das variáveis qualitativas
   └── Distribuição das variáveis quantitativas
3. Análise Bivariada
   ├── Matriz de correlação (heatmap)
   ├── Dispersão: variáveis climáticas × cnt
   └── Boxplots: condição climática e dia útil × cnt
4. Análise Multivariada
   ├── Violinplot: casual vs. registrado por estação/clima/dia
   ├── Heatmap de contingência: Estação × Clima × Média de Aluguéis
   └── Dispersão: Temperatura × Aluguéis por Estação
5. Pré-processamento
   ├── Tratamento de variáveis (OneHotEncoder, OrdinalEncoder)
   ├── Imputação de dados faltantes (SimpleImputer)
   └── Normalização (StandardScaler)
6. Validação e Modelagem
   ├── Método K-Fold (5 folds)
   ├── Regressão Linear (Baseline)
   ├── Random Forest
   ├── SVR (Support Vector Regressor)
   └── kNN Regressor
7. Comparação de Resultados (R², MAE, RMSE)
```

---

## 🔍 Principais Insights

### Fatores que mais influenciam a demanda
- **Temperatura** é o principal fator positivo (correlação de ~0,63 com `cnt`). A faixa ideal de demanda está entre **20°C e 30°C**.
- **Clima adverso** (chuva/neve) causa uma queda drástica e consistente nos aluguéis, independente da estação do ano.
- **Velocidade do vento** apresenta correlação negativa com os aluguéis: quanto mais vento, menos aluguéis.

### Perfis de usuários
- **Usuários registrados** garantem estabilidade ao negócio: mantêm aluguéis mesmo no inverno e em dias de semana, pois utilizam a bicicleta como meio de transporte regular.
- **Usuários casuais** têm pico aos fins de semana e nas estações mais quentes, indicando uso majoritariamente voltado ao lazer.

### Sazonalidade e tendência
- Existe sazonalidade forte ao longo do ano, com pico no verão/outono e queda no inverno.
- Comparando 2011 e 2012, o serviço apresentou clara tendência de crescimento, indicando adesão crescente ao longo do tempo.

---

## ⚙️ Pré-processamento

| Tipo de variável | Estratégia |
|---|---|
| Qualitativas Nominais | `OneHotEncoder` com `drop='first'` (evita multicolinearidade) |
| Qualitativas Ordinais | `OrdinalEncoder` (respeita a ordem de severidade) |
| Quantitativas Contínuas | `SimpleImputer(strategy='mean')` |
| Quantitativas Discretas | `SimpleImputer(strategy='median')` |
| Todas as features | `StandardScaler` (normalização final) |

**Variáveis removidas do treino:**
- `instant` — índice sem valor preditivo
- `dteday` — informação já representada por outras colunas
- `casual` e `registered` — sua soma é a própria variável alvo, o que causaria vazamento de dados (*data leakage*)

---

## 🤖 Modelos e Resultados

A validação foi feita com **K-Fold (k=5)**, garantindo que todos os dias do dataset passem pela etapa de teste.

| Modelo | R² | MAE | RMSE |
|---|---|---|---|
| Regressão Linear (Baseline) | ~0,79 | — | — |
| Random Forest | ~0,89 | — | — |
| **SVR (RBF Kernel)** | **melhor** | **melhor** | — |
| kNN Regressor | — | — | — |

> Os valores exatos dependem da execução do notebook, pois envolvem splits aleatórios.

### Modelo campeão: SVR
O **Support Vector Regressor** com kernel RBF foi o modelo de melhor desempenho, graças a:
- Capacidade de capturar relações não-lineares entre clima e demanda
- Robustez a outliers (dias atípicos de aluguel)
- Alta precisão após normalização adequada dos dados

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- `pandas` — manipulação de dados
- `numpy` — operações numéricas
- `matplotlib` / `seaborn` / `plotly` — visualizações
- `scikit-learn` — pré-processamento, modelos e métricas

---

## 🚀 Como Executar

1. Clone o repositório ou faça o download do notebook `Bike_Sharing.ipynb`
2. Instale as dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn
   ```
3. Execute o notebook em ordem — o dataset é carregado automaticamente via URL pública

---

## 📚 Contexto

Projeto desenvolvido como parte do **Bootcamp de Ciência de Dados — Atlântico Avanti**, cobrindo as etapas de análise exploratória de dados (EDA), pré-processamento e modelagem preditiva com técnicas de machine learning supervisionado.
