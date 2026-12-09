# 📊 Análise Exploratória de Dados (EDA) — Vendas

Este repositório contém um projeto completo de **Análise Exploratória de Dados (EDA)** desenvolvido em Python. O objetivo principal é transformar dados brutos de vendas (`vendas.csv`) em insights acionáveis por meio de limpeza de dados, análise estatística, métricas de negócio e visualizações gráficas.

---

## 📁 Estrutura do Repositório

```text
analise/
├── analise.ipynb   # Notebook principal com toda a narrativa, códigos, gráficos e insights
├── analise.py      # Script Python contendo o código estruturado para execução via terminal
└── vendas.csv      # Dataset original utilizado como fonte de dados para a análise
```

---

## 🔍 O que foi abordado neste projeto?

O fluxo de trabalho foi dividido em etapas lógicas de Ciência de Dados, cobrindo desde a ingestão dos dados até a extração de conclusões estratégicas:

### 1. Coleta e Inspeção Inicial dos Dados
* **Carregamento da base:** Leitura do arquivo `vendas.csv` utilizando a biblioteca `Pandas`.
* **Diagnóstico estrutural:** Verificação das dimensões do dataset (linhas e colunas), tipos de dados (`dtypes`) e visualização das primeiras e últimas amostras.
* **Resumo estatístico:** Cálculo de métricas descritivas básicas (média, mediana, desvio padrão, valores mínimos e máximos) para compreender a distribuição inicial das variáveis numéricas.

### 2. Limpeza e Tratamento de Dados (Data Cleaning)
* **Tratamento de valores ausentes:** Identificação e tratamento de dados nulos (`NaN`) para evitar distorções nos cálculos.
* **Remoção de duplicatas:** Verificação e eliminação de registros duplicados na base de vendas.
* **Padronização de formatos:** Conversão de colunas de datas para o formato `datetime` (permitindo análises temporais) e ajuste de tipagem de valores monetários e quantidades.

### 3. Engenharia de Atributos e Métricas de Negócio (KPIs)
* **Cálculo de Faturamento:** Criação/validação de colunas de receita total por transação.
* **Indicadores-Chave (KPIs):**
  * **Receita Total (Faturamento Bruto):** Soma global das vendas no período analisado.
  * **Ticket Médio:** Valor médio gasto por pedido ou cliente.
  * **Volume Total de Itens Vendidos:** Quantidade total de produtos comercializados.

### 4. Análise Exploratória e Segmentação
* **Desempenho por Produto/Categoria:** Identificação dos itens mais vendidos (Curva ABC / Top Produtos) e dos que geram maior receita.
* **Análise Temporal e Sazonalidade:** Evolução das vendas ao longo do tempo (mensal, semanal ou diária), identificando picos de demanda e períodos de baixa.
* **Análise Regional / Canais (se aplicável na base):** Comparativo de desempenho entre diferentes regiões, lojas ou métodos de pagamento.

### 5. Visualização de Dados (Data Visualization)
Construção de gráficos para facilitar a interpretação dos padrões encontrados:
* **Gráficos de Linha:** Para acompanhar a tendência e evolução temporal do faturamento.
* **Gráficos de Barras / Colunas:** Para comparar o desempenho entre produtos, categorias ou regiões.
* **Histogramas e Boxplots:** Para analisar a distribuição dos preços, quantidades e identificar possíveis *outliers* (valores atípicos).

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.x
* **Manipulação de Dados:** `Pandas`, `NumPy`
* **Visualização de Dados:** `Matplotlib`, `Seaborn`
* **Ambiente Interativo:** `Jupyter Notebook`

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
Certifique-se de ter o **Python** instalado em sua máquina. Recomenda-se o uso de um ambiente virtual (`venv`).

### Passo a passo

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd seu-repositorio/analise
   ```

3. **Instale as bibliotecas necessárias:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. **Execute a análise:**
   * **Para visualizar os gráficos e explicações passo a passo (Recomendado):**
     ```bash
     jupyter notebook analise.ipynb
     ```
   * **Para executar o script diretamente no terminal:**
     ```bash
     python analise.py
     ```

---

## 📌 Próximos Passos (Melhorias Futuras)

* [ ] Implementar um dashboard interativo utilizando **Streamlit** ou **Power BI**.
* [ ] Aplicar modelos de *Machine Learning* para previsão de demanda (séries temporais).
* [ ] Automatizar a geração de relatórios em PDF/HTML a partir do script `analise.py`.

---

## 🤝 Contribuição

Contribuições são sempre bem-vindas! Se você tiver sugestões de novas análises ou melhorias no código:
1. Faça um *Fork* do projeto.
2. Crie uma *Branch* para sua modificação (`git checkout -b feature/nova-analise`).
3. Faça o *Commit* das suas alterações (`git commit -m 'Adiciona nova visualização de dados'`).
4. Faça o *Push* para a *Branch* (`git push origin feature/nova-analise`).
5. Abra um *Pull Request*.

---

*Desenvolvido para portfólio e estudos em Análise de Dados.*