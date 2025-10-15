# Análise de Segmentação de Clientes (RFM) com SQL Avançado

![SQL](https://img.shields.io/badge/SQL-Avançado-blue?style=for-the-badge&logo=sqlite)
![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-1.5-blue?style=for-the-badge&logo=pandas)

Este projeto demonstra a aplicação de técnicas de **SQL avançado** para realizar uma **segmentação de clientes** de um grande e-commerce brasileiro, utilizando a metodologia **RFM (Recência, Frequência, Valor Monetário)**.

---

## 🎯 Objetivo de Negócio

O principal objetivo é transformar dados brutos de transações em insights acionáveis, segmentando a base de clientes para permitir a criação de estratégias de marketing e retenção personalizadas. A análise busca responder à pergunta: "Quais são os nossos melhores clientes, quais estão em risco e quais precisam de atenção?".

---

## 🛠️ Metodologia e Ferramentas

O projeto foi inteiramente conduzido dentro de um **Jupyter Notebook**, utilizando a biblioteca `sqlite3` do Python para criar um banco de dados em memória e executar as consultas SQL.

*   **Linguagem de Análise:** **SQL**
*   **Ambiente:** Python com Jupyter Notebook
*   **Bibliotecas:** Pandas (para carregar e exibir dados), SQLite3 (para o motor do banco de dados).
*   **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) do Kaggle.

### Destaques Técnicos da Query SQL

A análise é centralizada em uma única query SQL complexa que demonstra proficiência em:
-   **JOINs:** Para conectar dados de clientes, pedidos and pagamentos.
-   **Common Table Expressions (CTEs - Cláusula `WITH`):** Para organizar a lógica da query em etapas claras e legíveis.
-   **Funções de Agregação (`GROUP BY`):** Para calcular as métricas de Frequência e Valor Monetário.
-   **Window Functions (`NTILE`):** Para atribuir scores de 1 a 5 para cada métrica RFM de forma eficiente.
-   **Estruturas Condicionais (`CASE WHEN`):** Para criar os segmentos finais de clientes com base em seus scores.

---

## 📈 Resultados e Segmentos Criados

A query resultou na criação de uma tabela final que atribui cada cliente a um dos seguintes segmentos estratégicos:

-   **Campeões:** Clientes mais valiosos (compraram recentemente, com alta frequência e alto valor).
-   **Clientes Leais:** Clientes recorrentes que são a base do negócio.
-   **Novos Clientes Promissores:** Clientes que compraram recentemente mas ainda não têm alta frequência.
-   **Clientes em Risco:** Clientes que costumavam comprar com frequência mas não o fazem há algum tempo.
-   **Hibernando (Dormant):** Clientes que não compram há muito tempo e estão "perdidos".

| Segmento                  | Número de Clientes |
| :------------------------ | :----------------- |
| Precisam de Atenção       | 18815              |
| Clientes Leais            | 18736              |
| Campeões                  | 15346              |
| Clientes em Risco         | 14542              |
| Novos Clientes Promissores| 14396              |
| Hibernando (Inativos)     | 11522              |

---

## 🚀 Como Executar o Projeto

1.  Clone este repositório.
2.  Certifique-se de ter o Python e as bibliotecas Pandas e Jupyter instaladas.
3.  Coloque os arquivos `.csv` do dataset da Olist na mesma pasta.

4.  Abra e execute o Jupyter Notebook `analise_rfm_sql.ipynb`.
