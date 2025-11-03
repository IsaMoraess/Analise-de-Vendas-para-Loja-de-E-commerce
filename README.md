**(Início da Sugestão de README.md)**

# Análise de Vendas para Loja de E-commerce

**Autor(a):** Isabelly Moraes

## 📝 Descrição do Projeto

Este projeto consiste em uma Análise Exploratória de Dados (EDA) e Business Intelligence (BI) aplicada a um conjunto de dados fictícios de vendas de uma loja de E-commerce.
O objetivo principal é extrair *insights* valiosos que possam guiar a tomada de decisões estratégicas da empresa.

## 🛠️ Tecnologias Utilizadas

O projeto foi desenvolvido em um ambiente Jupyter Notebook e utilizou as seguintes bibliotecas Python:

  * **[Python](https://www.python.org/)**
  * **[Pandas](https://pandas.pydata.org/)**: Manipulação e análise de dados.
  * **[NumPy](https://numpy.org/)**: Suporte a arrays e cálculos numéricos.
  * **[Matplotlib](https://matplotlib.org/)**: Criação de gráficos estáticos.
  * **[Seaborn](https://seaborn.pydata.org/)**: Visualização estatística mais elaborada.

## 📊 Análises e Métricas Chave

As análises foram focadas em métricas de vendas, faturamento e desempenho logístico.

| Métrica Calculada | Detalhes |
| :--- | :--- |
| **Faturamento (Receita)** | Coluna criada a partir de `Preco_Unitario` \* `Quantidade`. |
| **Status de Entrega** | Classificação como 'Rápida' (SP, RJ, MG) ou 'Normal' (demais estados). |
| **Faturamento Total** | Soma total da receita no período de Janeiro a Abril de 2026. |

## 🔑 Principais Resultados e Insights

  * **Produtos Mais Vendidos (em Quantidade):** O **Monitor Ultrawide** lidera com 291 unidades vendidas, seguido de perto pelo **Laptop Gamer** (287 unidades).
  * **Performance por Categoria:** As categorias de **Hardware** (R$ 1.9M) e **Eletrônicos** (R$ 1.9M) são as principais fontes de faturamento da loja.
  * **Faturamento Mensal:** O mês de maior faturamento foi **Fevereiro de 2026** (R$ 1.559.932,11).
  * **Clientes de Alto Valor:** O projeto identificou e visualizou o perfil dos 10 clientes que mais contribuíram para a receita.

## ⚙️ Como Executar o Projeto

1.  **Clone o repositório:**

    ```bash
    git clone [seu-link-de-clone]
    ```

2.  **Instale as dependências:**

    ```bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

3.  **Execute o Notebook:**
    Abra o arquivo `AnáliseDeVendas.ipynb` no Jupyter Notebook ou JupyterLab.

    ```bash
    jupyter notebook AnáliseDeVendas.ipynb
    ```

-----

*Lembre-se de substituir os *placeholders* como `[coloque o link do seu GitHub aqui]`, `[seu-link-de-clone]` e quaisquer links que você queira adicionar\!*
