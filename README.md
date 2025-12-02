# 📊 Análise de Churn em Empresa SaaS (ERP para PMEs)


## Resumo Executivo
Este projeto analisa o churn de clientes de uma empresa SaaS de ERP para pequenas e médias empresas, com o objetivo de identificar padrões de cancelamento e fatores associados à retenção. A partir de uma base de dados estruturada, foram aplicadas técnicas de limpeza, engenharia de variáveis e análise exploratória em Python. Os resultados evidenciam que o churn está fortemente associado ao tempo de permanência, ao tipo de contrato e ao nível de engajamento do cliente, fornecendo insights diretos para estratégias de retenção e produto.

---

## Índice
[1. Visão Geral do Projeto](https://github.com/tahbritos/EDA-churn/tree/main#1-vis%C3%A3o-geral-do-projeto)

[2. Contexto de Negócio](https://github.com/tahbritos/EDA-churn/tree/main#2-contexto-de-neg%C3%B3cio)

[3. Hipóteses Investigadas](https://github.com/tahbritos/EDA-churn/tree/main#3-hip%C3%B3teses-investigadas)

[4. Tecnologias Utilizadas](https://github.com/tahbritos/EDA-churn/tree/main#4-tecnologias-utilizadas)

[5. Metodologia Aplicada](https://github.com/tahbritos/EDA-churn/tree/main#5-metodologia-aplicada)

[6. Dicionário de Dados (Principais Colunas)](https://github.com/tahbritos/EDA-churn/tree/main#6-dicion%C3%A1rio-de-dados-principais-colunas)

[7. Principais Descobertas da Análise](https://github.com/tahbritos/EDA-churn/tree/main#7-principais-descobertas-da-an%C3%A1lise)

[8. Resultado do Projeto](https://github.com/tahbritos/EDA-churn/tree/main#8-resultado-do-projeto)

---

## 1. Visão Geral do Projeto
Este projeto tem como objetivo analisar o **churn de clientes** de uma empresa de tecnologia que opera no modelo **SaaS (Software as a Service)**, oferecendo um sistema **ERP para pequenas e médias empresas**.

A partir de um business case realista e de uma base de dados estruturada, foi conduzido um processo completo de:

- Limpeza e validação dos dados  
- Análise Exploratória de Dados (EDA)  
- Engenharia de variáveis  
- Análise univariada, bivariada e multivariada  
- Construção de métricas estratégicas de churn  
- Criação de score de engajamento de clientes  

Todo o estudo foi desenvolvido **exclusivamente em Python**, com foco analítico e de negócio.

---

## 2. Contexto de Negócio
A empresa realizou um levantamento interno indicando um possível **aumento recente no churn**. Como o modelo de negócio é baseado em **receita recorrente**, o cancelamento de clientes impacta diretamente:

- Faturamento  
- Previsibilidade financeira  
- Crescimento sustentável  

O desafio proposto no business case foi investigar:

- Se o churn realmente aumentou;
- Quais fatores mais influenciam o cancelamento;
- Quais perfis de clientes apresentam maior risco.

---

## 3. Hipóteses Investigadas
As seguintes hipóteses nortearam toda a análise:

- A taxa de churn aumentou nos últimos meses?  
- Há diferença de churn entre planos mensais, trimestrais e anuais?  
- Clientes que usam menos a plataforma cancelam mais?  
- O engajamento no uso do sistema está relacionado ao churn?  
- Empresas com maior tempo de permanência apresentam menor risco?  
- O perfil financeiro (receita) influencia o cancelamento?  

---

## 4. Tecnologias Utilizadas
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  
- Git & GitHub  

---

## 5. Metodologia Aplicada

### 5.1 Tratamento e Qualidade dos Dados
- Verificação de valores nulos  
- Padronização de categorias  
- Validação de tipos de dados  
- Verificação de consistência de receitas, datas e flags  

### 5.2 Engenharia de Variáveis
- Criação de faixas de permanência  
- Criação de faixas de receita mensal  
- Conversão do uso de funcionalidades em score numérico  
- Construção de um score geral de engajamento  
- Criação de faixas de engajamento (Baixo, Médio e Alto)  

### 5.3 Análise Exploratória de Dados (EDA)
- Distribuições univariadas  
- Análises cruzadas (bivariadas)  
- Análises multivariadas com churn  
- Gráficos: barras, histogramas, boxplots e tabelas cruzadas  
- Análise temporal do churn  

---

## 6. Dicionário de Dados (Principais Colunas)

| Coluna | Descrição |
|--------|-----------|
| Tipo de empresa | Porte da empresa (Micro ou Pequena) |
| Funcionários | Faixa de número de funcionários |
| Fundação da empresa | Ano de fundação |
| Meses de permanência | Tempo de permanência do cliente em meses |
| Receita mensal | Valor mensal pago pelo cliente |
| Receita total | Receita acumulada no período |
| Contrato | Tipo de contrato (Mês a mês, Trimestral, Anual) |
| Churn | Cliente cancelou (Sim/Não) |
| mes_churn | Mês em que o churn ocorreu |
| Possui mais de um sócio | Indica se há mais de um sócio |
| Emissão de boletos | Uso de emissão de boletos |
| Utiliza serviços financeiros | Uso de serviços financeiros |
| Faz conciliação bancária | Manual, Automática ou Não faz |
| Frequência Uso: Módulo Financeiro | Intensidade de uso |
| Frequência Uso: Emissão NF | Intensidade de uso |
| Frequência Uso: Integração Bancária | Intensidade de uso |
| Frequência Uso: Módulo de Vendas | Intensidade de uso |
| Frequência Uso: Relatórios | Intensidade de uso |
| Frequência Uso: APIs de Integração | Intensidade de uso |

---

## 7. Principais Descobertas da Análise
- O churn está concentrado nos estágios iniciais do relacionamento com o cliente.  
- Clientes com baixo engajamento no sistema apresentam risco significativamente maior de cancelamento.  
- O tempo de permanência é um dos fatores mais relevantes para retenção.  
- O tipo de contrato influencia o churn, com contratos mensais apresentando maior instabilidade.  
- O score de engajamento mostrou-se uma variável estratégica para identificação de risco.  

---

## 8. Resultado do Projeto
Este projeto permite:

- Identificar perfis de clientes com maior risco de churn  
- Apoiar decisões estratégicas de retenção e produto  
- Demonstrar domínio de Análise Exploratória de Dados aplicada a negócio  
- Servir como case completo de portfólio em Data Analytics  
