# 📊 Guia Prático de SQL para Análise, Ciência e Engenharia de Dados

![SQL](https://img.shields.io/badge/SQL-Analytics-025E8C?style=for-the-badge&logo=postgresql&logoColor=white)
![BigQuery](https://img.shields.io/badge/Google_BigQuery-Cloud_DW-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-PL%2FSQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em_Evolu%C3%A7%C3%A3o-2EA44F?style=for-the-badge)

Repositório estruturado como trilha de estudos progressiva e guia de consulta rápida em **SQL**, cobrindo desde consultas básicas (DQL) até modelagem analítica, funções de janela e casos reais de negócio em varejo, atacado e logística.

---

## 🎯 Objetivos do Repositório

- Consolidar a sintaxe e a ordem lógica de execução de consultas SQL.
- Documentar padrões de limpeza e transformação de dados diretamente no banco (**ELT**).
- Comparar sintaxes entre os principais dialetos corporativos (**GoogleSQL / BigQuery**, **Oracle PL/SQL** e **PostgreSQL**).
- Construir um acervo de consultas reutilizáveis e estudos de caso prontos para portfólio.

---

## 🗺️ Trilha de Estudos (Módulos)

| # | Módulo | Principais Comandos e Conceitos | Acesso | Status |
| :-: | :--- | :--- | :-: | :-: |
| **01** | **Fundamentos e DQL** | `SELECT`, `FROM`, `DISTINCT`, `AS`, `LIMIT`, PK/FK, ordem de execução | [Abrir](./01-fundamentos-e-select/) | 🟢 Concluído |
| **02** | **Filtros e Ordenação** | `WHERE`, `AND`/`OR`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`, `ORDER BY` | [Abrir](./02-filtros-e-ordenacao/) | 🟡 Em andamento |
| **03** | **Agregações e Grupos** | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `ROUND`, `GROUP BY`, `HAVING` | [Abrir](./03-agregacoes-e-agrupamentos/) | ⚪ Pendente |
| **04** | **Tratamento e Lógica** | `CASE WHEN`, `COALESCE`/`NVL`, `CAST`, strings e datas (`DATE_DIFF`) | [Abrir](./04-tratamento-de-dados-e-logica/) | ⚪ Pendente |
| **05** | **Relacionamentos e Joins** | `INNER`, `LEFT`, `RIGHT`, `FULL OUTER JOIN`, `UNION` vs `UNION ALL` | [Abrir](./05-relacionamentos-e-joins/) | ⚪ Pendente |
| **06** | **Subqueries e CTEs** | Subconsultas no `WHERE`/`FROM`, modularização com `WITH ... AS` | [Abrir](./06-subqueries-e-ctes/) | ⚪ Pendente |
| **07** | **Window Functions** | `OVER()`, `PARTITION BY`, `ROW_NUMBER`, `RANK`, `LAG`, `LEAD`, Curva ABC | [Abrir](./07-window-functions/) | ⚪ Pendente |
| **08** | **DDL, DML e Views** | `CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`, `CREATE VIEW` | [Abrir](./08-ddl-dml-e-views/) | ⚪ Pendente |
| **09** | **Performance e Dialetos** | Particionamento, *clustering*, `EXPLAIN`, BigQuery vs Oracle vs Postgres | [Abrir](./09-performance-e-dialetos/) | ⚪ Pendente |
| **10** | **Projetos Práticos** | Auditoria de Estoque Fantasma, Ruptura Comercial e Impacto Financeiro | [Abrir](./10-projetos-praticos/auditoria-estoque-ruptura/) | 🟡 Em andamento |

---

## ✅ Checklist de Progresso

- [x] **Módulo 01:** Estrutura relacional, ordem lógica de execução e consultas básicas (`SELECT`, `AS`, `DISTINCT`, `LIMIT`).
- [ ] **Módulo 02:** Filtros compostos, padrões de texto (`LIKE`), tratamento de nulos e ordenação múltipla.
- [ ] **Módulo 03:** Métricas consolidadas (`SUM`, `AVG`, `COUNT`) e diferença prática entre `WHERE` e `HAVING`.
- [ ] **Módulo 04:** Conversão de tipos (`CAST`), manipulação de strings/datas e regras de negócio com `CASE WHEN`.
- [ ] **Módulo 05:** Cruzamento de múltiplas tabelas com `JOIN` e empilhamento de resultados com `UNION`.
- [ ] **Módulo 06:** Quebra de lógicas complexas em blocos legíveis utilizando CTEs (`WITH`).
- [ ] **Módulo 07:** Rankings dinâmicos, comparações temporais e acumulados com funções de janela.
- [ ] **Módulo 08:** Criação de tabelas, manipulação de registros e automação de consultas com `VIEW`.
- [ ] **Módulo 09:** Boas práticas de custo e performance em nuvem + guia de tradução entre dialetos SQL.
- [ ] **Módulo 10:** Documentação completa do case de Auditoria de Estoque e Ruptura (Python + BigQuery + SQL).

---

## 📁 Estrutura de Pastas

```text
guia-pratico-sql/
├── README.md
├── 01-fundamentos-e-select/
│   ├── README.md
│   └── exemplos.sql
├── 02-filtros-e-ordenacao/
├── 03-agregacoes-e-agrupamentos/
├── 04-tratamento-de-dados-e-logica/
├── 05-relacionamentos-e-joins/
├── 06-subqueries-e-ctes/
├── 07-window-functions/
├── 08-ddl-dml-e-views/
├── 09-performance-e-dialetos/
└── 10-projetos-praticos/
    └── auditoria-estoque-ruptura/
```

---

## ⚙️ Ordem Lógica de Execução no SQL (Cola Rápida)

Embora a consulta comece com `SELECT`, o banco de dados processa os comandos nesta sequência:

```sql
1. FROM / JOIN   -- Define as tabelas de origem e os cruzamentos
2. WHERE         -- Filtra linhas brutas antes dos cálculos
3. GROUP BY      -- Agrupa registros em categorias
4. HAVING        -- Filtra grupos já agregados (SUM, COUNT, AVG)
5. SELECT        -- Seleciona colunas e executa cálculos/aliases
6. ORDER BY      -- Ordena o resultado final (ASC / DESC)
7. LIMIT         -- Limita a quantidade de linhas retornadas
```

---

## 📝 Padrão de Documentação por Módulo

Cada pasta segue o mesmo roteiro para facilitar revisões rápidas no dia a dia:

1. **Resumo Direto:** Para que serve o recurso e quando usar.
2. **Sintaxe Base:** Modelo mínimo pronto para consulta.
3. **Armadilhas Comuns:** Erros frequentes e como evitar.
4. **Scripts Comentados (`.sql`):** Exemplos práticos aplicados a dados reais de estoque, vendas e compras.

---

## 🛠️ Ambiente e Ferramentas Utilizadas

- **Google BigQuery:** Data Warehouse em nuvem (GoogleSQL) para armazenamento e consultas analíticas.
- **Google Colab (Python + Pandas):** Pipelines ETL para extração, limpeza e carga de dados.
- **Oracle SQL / PostgreSQL:** Referências de sintaxe para bancos relacionais e ERPs corporativos.
- **Git & GitHub:** Controle de versão e documentação técnica.
