[⬅️ Voltar ao Índice Principal](../README.md)

# 📘 Módulo 01 — Fundamentos do SQL e Consultas Básicas (DQL)

![Módulo](https://img.shields.io/badge/M%C3%B3dulo-01-025E8C?style=flat-square)
![Categoria](https://img.shields.io/badge/Subconjunto-DQL-4285F4?style=flat-square)
![Nível](https://img.shields.io/badge/N%C3%ADvel-Fundamentos-2EA44F?style=flat-square)

---

## 🎯 Para que serve

O **SQL (Structured Query Language)** é a linguagem padrão para consultar, cruzar e transformar dados em bancos relacionais (Oracle, PostgreSQL) e Data Warehouses em nuvem (Google BigQuery).

Na rotina de Análise, Ciência e Engenharia de Dados, o foco principal está no subconjunto **DQL (Data Query Language)** — responsável pela leitura e extração estruturada de informações.

---

## 🧱 Conceitos Fundamentais

### 1. Estrutura Relacional
Os dados são organizados em **tabelas** com estrutura rígida:
- **Colunas (Atributos):** Definem qual informação é armazenada e o seu tipo de dado (`INT64`, `FLOAT64`, `STRING`, `DATE`, `BOOL`).
- **Linhas (Registros):** Representam cada ocorrência individual (ex: um SKU do estoque ou uma venda registrada).

### 2. Chaves de Relacionamento
- **Chave Primária (`PK` — Primary Key):** Identificador único de cada linha na tabela. Não aceita valores repetidos nem nulos (ex: `codigo_produto` no cadastro de produtos).
- **Chave Estrangeira (`FK` — Foreign Key):** Referência à chave primária de outra tabela, permitindo cruzar bases distintas sem duplicar informações (ex: `codigo_produto` na tabela de pedidos de compra).

### 3. Ordem de Escrita vs. Ordem Lógica de Execução
Você começa a consulta escrevendo `SELECT`, mas o motor do banco processa as cláusulas em outra ordem:

| Ordem de Execução | Cláusula | O que o banco faz |
| :-: | :--- | :--- |
| **1º** | `FROM` / `JOIN` | Localiza a tabela de origem e executa eventuais cruzamentos. |
| **2º** | `WHERE` | Filtra linha por linha antes de qualquer cálculo ou agrupamento. |
| **3º** | `GROUP BY` | Agrupa os registros em categorias. |
| **4º** | `HAVING` | Filtra grupos já agregados (`SUM`, `COUNT`, `AVG`). |
| **5º** | `SELECT` | Seleciona as colunas, executa cálculos e aplica apelidos (`AS`). |
| **6º** | `DISTINCT` | Remove linhas duplicadas do resultado final. |
| **7º** | `ORDER BY` | Ordena as linhas de saída (`ASC` ou `DESC`). |
| **8º** | `LIMIT` | Restringe a quantidade de linhas exibidas. |

---

## 📋 Sintaxe Base (Cola Rápida)

| Comando | Função | Exemplo Rápido |
| :--- | :--- | :--- |
| **`SELECT`** | Define quais colunas serão retornadas | `SELECT codigo_produto, descricao` |
| **`FROM`** | Define a tabela de origem | ``FROM `projeto.dataset.tabela` `` |
| **`AS`** | Cria apelidos (*aliases*) para colunas ou cálculos | `estoque_atual AS saldo_erp` |
| **`DISTINCT`** | Retorna apenas valores únicos (sem repetição) | `SELECT DISTINCT status_auditoria` |
| **`LIMIT`** | Limita a quantidade de registros exibidos | `LIMIT 10` |

### Molde Mínimo
```sql
SELECT
  coluna_1,
  coluna_2 AS apelido_coluna
FROM
  `projeto.dataset.tabela`
LIMIT 10;
```

---

## ⚠️ Armadilhas Comuns

- **Evite `SELECT *` em produção (especialmente no BigQuery):** Bancos colunares cobram e consomem processamento pela quantidade de colunas lidas. Selecione apenas as colunas necessárias para a análise.
- **Erros de apelido no `WHERE`:** Como o `WHERE` é executado antes do `SELECT`, o banco ainda não conhece apelidos criados com `AS` na maioria dos dialetos (como Oracle e PostgreSQL).
- **Crases no BigQuery:** No GoogleSQL (BigQuery), caminhos completos de tabelas com hífen no nome do projeto exigem crases (`` `projeto-logistica-dados.logistica.tabela` ``).
- **Cuidado com `DISTINCT` em excesso:** O `DISTINCT` analisa a combinação de **todas** as colunas listadas no `SELECT`, não apenas da primeira.

---

## 💻 Exemplos Práticos Comentados

Os exemplos abaixo utilizam a tabela de auditoria de estoque no Google BigQuery (`projeto-logistica-dados.logistica.auditoria_inteligente_rupturas`).

### 1. Leitura básica selecionando apenas colunas essenciais
```sql
-- Boas práticas: listar apenas as colunas necessárias e limitar a amostra na exploração inicial
SELECT
  codigo_produto,
  descricao,
  estoque_atual,
  media_venda_dia
FROM
  `projeto-logistica-dados.logistica.auditoria_inteligente_rupturas`
LIMIT 20;
```

### 2. Uso de apelidos (`AS`) e colunas calculadas
```sql
-- Cria métricas derivadas em tempo de leitura sem alterar a tabela original
SELECT
  codigo_produto AS sku,
  descricao AS produto,
  estoque_atual,
  custo_unitario,
  ROUND(estoque_atual * custo_unitario, 2) AS capital_imobilizado_rs
FROM
  `projeto-logistica-dados.logistica.auditoria_inteligente_rupturas`
LIMIT 15;
```

### 3. Mapeando categorias únicas com `DISTINCT`
```sql
-- Útil para auditar quais classificações existem em uma coluna categórica
SELECT DISTINCT
  status_auditoria
FROM
  `projeto-logistica-dados.logistica.auditoria_inteligente_rupturas`;
```

---

## ➡️ Navegação

- [🏠 Índice Principal](../README.md)
- [Próximo Módulo: 02 — Filtros e Ordenação ➡️](../02-filtros-e-ordenacao/)




---

## ➡️ Navegação

- [⬅️ Módulo Anterior: 07 — Window Functions](../07-window-functions/)
- [🏠 Índice Principal](../README.md)
- [Próximo Módulo: 09 — Performance e Dialetos ➡️](../09-performance-e-dialetos/)
