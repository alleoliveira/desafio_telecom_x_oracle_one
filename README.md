
# 📊 Telecom X — Análise de Evasão de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![EDA](https://img.shields.io/badge/EDA-Exploratory%20Data%20Analysis-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 🧠 Visão Geral

Este projeto realiza uma **Análise Exploratória de Dados (EDA)** para investigar os fatores associados à **evasão de clientes (churn)** na empresa fictícia **Telecom X**.

A empresa enfrenta um alto índice de cancelamento de clientes e precisa compreender os fatores que levam à perda de usuários. O objetivo é gerar **insights estratégicos** que apoiem:

- estratégias de retenção de clientesa
- futuras etapas de **modelagem preditiva de churn**
- tomada de decisão orientada por dados

---

# 🎯 Objetivo do Projeto

Identificar padrões que expliquem **por que clientes cancelam o serviço**, respondendo perguntas como:

- Clientes com menor tempo de permanência cancelam mais?
- O tipo de contrato influencia o churn?
- O valor pago mensalmente está associado à evasão?
- Métodos de pagamento apresentam padrões diferentes?
- O tipo de serviço contratado influencia a permanência do cliente?

---

# ⚙️ Tecnologias Utilizadas

- **Python**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Requests**
- **Google Colab / Jupyter Notebook**

---

# 📥 Fonte dos Dados

Os dados foram obtidos a partir de uma **API em formato JSON** e convertidos para um **DataFrame do Pandas** para facilitar o tratamento e análise.

Principais etapas da ETL:

1. Extração dos dados via API
2. Conversão para DataFrame
3. Normalização da estrutura JSON
4. Validação da qualidade dos dados

---

# 🧹 Limpeza e Tratamento dos Dados

Durante a análise inicial foram identificadas algumas inconsistências que precisaram ser tratadas.

### Padronização de colunas

Todos os nomes de colunas foram convertidos para minúsculas e padronizados com underscore.

```python
df.columns = (
    df.columns
    .str.lower()
    .str.replace('.', '_', regex=False)
)
```

### Conversão de tipos

A variável `account_charges_total` foi convertida para formato numérico:

```python
df['account_charges_total'] = pd.to_numeric(
    df['account_charges_total'],
    errors='coerce'
)
```

Foram identificados **11 valores nulos**, que pertenciam a clientes com:

```
customer_tenure = 0
```

Esses clientes ainda não tinham acumulado cobranças, portanto o valor foi substituído por **0**.

---

### Conversão de variáveis binárias

Variáveis categóricas como:

```
Yes / No
```

foram convertidas para:

```
1 / 0
```

Isso facilita análises estatísticas e criação de visualizações.

---

# 📈 Engenharia de Variáveis

Foi criada a variável **`contas_diarias`**, derivada da cobrança mensal:

```python
df['contas_diarias'] = df['account_charges_monthly'] / 30
```

Essa variável permite uma análise mais granular do custo percebido pelo cliente.

---

# 📊 Análise Descritiva

Principais métricas observadas:

| Métrica | Valor aproximado |
|-------|-----------------|
Tempo médio de permanência | 32 meses |
Cobrança mensal média | 64 |
Cobrança total média | 2277 |

---

# 📉 Taxa Geral de Churn

A taxa de evasão observada foi:

```
26.54%
```

Isso significa que **aproximadamente 1 em cada 4 clientes cancela o serviço**.

---

# 🔍 Principais Fatores Associados ao Churn

## ⏳ Tempo de Permanência

Clientes que cancelaram apresentam **tempo de permanência muito menor**.

| Status | Tenure Mediano |
|------|---------------|
Clientes ativos | 38 meses |
Clientes que cancelaram | 10 meses |

---

## 📄 Tipo de Contrato

| Tipo de Contrato | Taxa de Churn |
|-----------------|---------------|
Month-to-month | **42.7%** |
One year | 11.2% |
Two year | 2.8% |

Clientes com contratos mensais apresentam **risco significativamente maior de evasão**.

---

## 💳 Método de Pagamento

| Método | Taxa de Churn |
|------|---------------|
Electronic check | **45%** |
Bank transfer | 16% |
Credit card | 15% |
Mailed check | 19% |

Clientes que utilizam **electronic check** cancelam com maior frequência.

---

## 🌐 Tipo de Serviço de Internet

| Serviço | Taxa de Churn |
|------|---------------|
Fiber optic | **41%** |
DSL | 18% |
Sem internet | 7% |

Clientes com **fibra óptica apresentam maior taxa de evasão**, possivelmente associada ao custo do serviço.

---

# 📊 Visualizações Utilizadas

Foram criadas visualizações para facilitar a interpretação dos dados:

- Distribuição de churn
- Tempo de permanência por churn (boxplot)
- Churn por tipo de contrato
- Churn por tipo de internet
- Heatmap de correlação entre variáveis numéricas

---

# 🧾 Conclusões

A análise identificou padrões importantes associados à evasão de clientes:

**Principais fatores de churn:**

- Baixo tempo de permanência
- Contratos mensais
- Cobrança mensal mais elevada
- Método de pagamento electronic check
- Planos de fibra óptica

---

# 💡 Recomendações Estratégicas

Com base nos resultados, algumas estratégias podem reduzir o churn:

- Incentivar migração para **contratos de longo prazo**
- Criar **programas de fidelização para novos clientes**
- Reavaliar a **percepção de valor de planos mais caros**
- Monitorar clientes com **maior risco de evasão**

---

# 🔮 Próximos Passos

Os insights obtidos neste projeto podem apoiar:

- desenvolvimento de **modelos preditivos de churn**
- sistemas de **detecção precoce de cancelamento**
- estratégias de **retenção baseadas em dados**

---

# 👨‍💻 Autor

Projeto desenvolvido por **ALLE OLIVEIRA** como parte de estudos em **Data Science** no programa **ORACLE ONE** em parceria com a **Alura**.