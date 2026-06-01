# 📊 Consultoria de Análise de Dados — O Raio-X do E-commerce

> Projeto desenvolvido durante o curso de Python no **SENAI**, com foco em análise de dados de e-commerce utilizando pandas e matplotlib.

---

## 🗂️ Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#️-como-executar)
- [Outputs Gerados](#-outputs-gerados)

---

## 📌 Sobre o Projeto

Simulação de uma consultoria de dados aplicada a um negócio de e-commerce. O projeto percorre todo o ciclo de análise: da criação da base de dados até a geração de relatórios e visualizações para apoio à tomada de decisão.

O script principal está em [`analise_ecommerce.py`](./analise_ecommerce.py).

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca   | Uso                               |
|--------------|-----------------------------------|
| `pandas`     | Manipulação e análise de dados    |
| `matplotlib` | Geração de gráficos               |
| `openpyxl`   | Exportação de relatório em Excel  |

---

## 🔄 Estrutura do Projeto

```
Python_Senai/
├── analise_ecommerce.py      # Script principal
├── faturamento_categoria.png # Gráfico gerado (após execução)
├── relatorio_ecommerce.xlsx  # Relatório Excel (após execução)
└── README.md
```

O script é organizado em **4 fases**:

---

### Fase 1 — Criação da Base de Dados

Três tabelas são criadas do zero em memória:

| Tabela     | Registros | Detalhes                                    |
|------------|-----------|---------------------------------------------|
| `Clientes` | 6         | ID, Nome, Estado (SP, RJ, MG, BA)           |
| `Produtos` | 5         | Eletrônicos e Escritório — R$ 80 a R$ 5.000 |
| `Vendas`   | 15        | Transações ligando clientes a produtos      |

---

### Fase 2 — Transformação e Enriquecimento

As três tabelas são mescladas via `merge`. A partir da tabela unificada são derivadas duas novas colunas:

| Coluna               | Descrição                                              |
|----------------------|--------------------------------------------------------|
| `Valor_Total`        | `Quantidade × Preco_Unitario`                          |
| `Prioridade_Entrega` | `Expresso` se `Valor_Total > R$ 1.000`, senão `Normal` |

---

### Fase 3 — Análise de Negócios

Geração de **4 insights** a partir dos dados enriquecidos:

| # | Análise                              |
|---|--------------------------------------|
| 1 | 💰 Faturamento total por categoria   |
| 2 | 📦 Quantidade vendida por estado     |
| 3 | 🏆 Ranking dos Top 3 clientes        |
| 4 | 🔌 Produto eletrônico mais vendido   |

---

### Fase 4 — Visualização e Exportação

Geração de gráfico de barras com percentuais de faturamento por categoria e exportação do dataset completo para Excel.

---

## ▶️ Como Executar

**1. Clone o repositório:**
```bash
git clone https://github.com/rosystt/Python_Senai.git
cd Python_Senai
```

**2. Instale as dependências:**
```bash
pip install pandas matplotlib openpyxl
```

**3. Execute o script:**
```bash
python analise_ecommerce.py
```

---

## 📁 Outputs Gerados

| Arquivo                    | Descrição                                     |
|----------------------------|-----------------------------------------------|
| `faturamento_categoria.png` | Gráfico de barras em alta resolução (300 DPI) |
| `relatorio_ecommerce.xlsx` | Dataset completo exportado em Excel           |

---

<div align="center">
  <sub>Desenvolvido com 💙 durante o curso de Python no SENAI</sub>
</div>
