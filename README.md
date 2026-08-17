# 📊 Dashboard de Análise Financeira — Power BI

Projeto de Business Intelligence desenvolvido durante o curso **Microsoft Power BI para Business Intelligence e Data Science** (Data Science Academy), com tratamento de dados no Power Query, modelagem DAX e construção de um dashboard executivo para análise de Receitas e Despesas.

![Dashboard de Análise Financeira](imagens/dashboard-financeiro.png)

---

## 🎯 Contexto do Problema

Uma empresa fictícia precisava de uma visão consolidada de suas finanças para apoiar decisões estratégicas. O desafio era transformar uma planilha bruta — com **cada mês em uma coluna separada** (formato "wide", pouco amigável para análise) — em um modelo de dados relacional, e a partir dele construir indicadores e visualizações que respondessem a perguntas de negócio como:

- Qual o total de Receitas e Despesas da empresa?
- Qual a Margem de Lucro?
- Quais componentes (Vendas, Aluguéis, Salários, Marketing etc.) mais impactam o resultado?
- Como Receitas e Despesas evoluem por Ano, dentro da hierarquia Tipo → Componente?
- Onde estão os segmentos de maior e menor volume financeiro, para orientar o planejamento estratégico?

---

## 🛠️ Etapas do Projeto

### 1. Diagnóstico dos dados brutos
A base original trazia uma coluna de data para cada mês (`01/01/2019`, `01/02/2019`, ...), o que tornava cada mês uma "variável independente" — um problema clássico de modelagem, pois impede análises temporais dinâmicas e cria dezenas de colunas redundantes.

**Antes** — 13 colunas de data, uma para cada mês:
![Planilha antes da transformação](imagens/antes.png)

**Depois** — estrutura relacional, pronta para análise, com uma única coluna de data e uma única coluna de valor:
![Planilha depois da transformação](imagens/depois.png)

### 2. Transformação no Power Query
- Definição da primeira linha como cabeçalho
- **Unpivot (despivotar)** de todas as colunas de data, transformando o formato *wide* em formato *long*: uma única coluna `Data` e uma única coluna `Valor`

```m
= Table.UnpivotOtherColumns(
    #"Tipo Alterado1",
    {"Tipo", "Componente"},
    "Data",
    "Valor"
)
```

Esse passo foi o ponto-chave da modelagem: com `Tipo`, `Componente`, `Data` e `Valor` em colunas próprias, o modelo passa a suportar filtros, hierarquias e cálculos temporais corretamente.

### 3. Modelagem DAX
Criação de uma tabela de medidas dedicada (*Tabela de Medidas — Indicadores Financeiros*), separando lógica de negócio dos dados brutos:

```dax
Total Receitas = CALCULATE(SUM(DadosFinanceiros[Valor]), DadosFinanceiros[Tipo] = "Receitas")

Total Despesas = CALCULATE(SUM(DadosFinanceiros[Valor]), DadosFinanceiros[Tipo] = "Despesas")

Lucro Total = [Total Receitas] - [Total Despesas]

Margem Lucro % = DIVIDE([Lucro Total], [Total Receitas], 0)
```

### 4. Construção do Dashboard
Painel único reunindo:
- **Cartões (KPIs):** Total de Receitas, Total de Despesas, Margem de Lucro
- **Gráfico de barras:** Total de Receitas por Componente
- **Gráfico de linha/área:** Total de Despesas por Componente, com linha de média
- **Tabela matricial:** Receitas e Despesas por Componente e por Ano, com hierarquia Tipo → Componente
- **Visual de segmentação:** identificação de clusters (segmentos) de maior e menor valor médio, apoiando o plano estratégico da empresa

---

## 📈 Principais Insights

- Total de Receitas de **1,92 Mi** e Total de Despesas de **1,15 Mi**, resultando em uma Margem de Lucro de **39,96%**
- **Vendas** é o componente de maior peso nas Receitas (1.359,34 Mil), muito à frente do segundo colocado (Licenciamento, 232,2 Mil)
- **Administrativo** é o componente de maior peso nas Despesas, com queda acentuada até os componentes de menor impacto (Segurança e Marketing), em torno da média de 192.152,83
- A segmentação identificou dois grupos de comportamento financeiro distintos — Segmento 1 (média de 37,76 Mil) e Segmento 2 (média de 12,83 Mil) — útil para priorizar componentes no planejamento estratégico

---

## 🧰 Tecnologias e Ferramentas

- **Power BI Desktop**
- **Power Query (M)** — limpeza e transformação dos dados
- **DAX** — medidas e indicadores calculados
- **Excel** — base de dados original (fictícia)

---

## 📂 Estrutura do Repositório

```
├── imagens/
│   ├── antes.png                  # planilha original, antes da transformação
│   ├── depois.png                 # planilha após o unpivot no Power Query
│   └── dashboard-financeiro.png   # print do dashboard final
├── dashboardfinanceiro.pbix       # arquivo do Power BI (dados, Power Query e DAX)
└── README.md
```

---

## 🚀 Como visualizar

1. A imagem no topo deste README já mostra o dashboard completo
2. Para explorar os filtros interativos, baixe o arquivo [`dashboardfinanceiro.pbix`](dashboardfinanceiro.pbix) e abra com o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)

---

## 🎓 Sobre o projeto

Desenvolvido como parte do curso **Microsoft Power BI para Business Intelligence e Data Science** (Data Science Academy), com ajustes e aprofundamentos próprios na etapa de tratamento de dados e modelagem.
