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


[⬅️ Voltar ao Índice Principal](../README.md)

# 🏗️ Módulo 08 — Criação de Estruturas, Manipulação de Dados e Relatórios (DDL, DML e Views)

![Módulo](https://img.shields.io/badge/M%C3%B3dulo-08-025E8C?style=flat-square)
![Categoria](https://img.shields.io/badge/Subconjuntos-DDL_%7C_DML_%7C_DQL-4285F4?style=flat-square)
![Nível](https://img.shields.io/badge/N%C3%ADvel-Intermedi%C3%A1rio-F59E0B?style=flat-square)

---

## 🎯 Para que serve

Além de consultar informações existentes, o SQL permite construir a estrutura do banco de dados, alimentar e manter os registros atualizados e automatizar relatórios recorrentes para ferramentas de BI e dashboards.

| Operação | Subconjunto SQL | Comandos Principais |
| :--- | :--- | :--- |
| Criar bancos, schemas e tabelas | **DDL** (*Data Definition Language*) | `CREATE DATABASE`, `CREATE SCHEMA`, `CREATE TABLE`, `DROP` |
| Inserir, alterar e apagar registros | **DML** (*Data Manipulation Language*) | `INSERT INTO`, `UPDATE`, `DELETE` |
| Gerar e automatizar relatórios | **DQL / DDL** | `SELECT`, `GROUP BY`, `ORDER BY`, `CREATE VIEW` |

---

## 🗄️ 1. Criação de Banco de Dados (DDL)

Cria o ambiente principal onde as tabelas serão armazenadas.

```sql
-- Padrão PostgreSQL / MySQL
CREATE DATABASE logistica_atacado;

-- Selecionar o banco recém-criado (MySQL)
USE logistica_atacado;
```

> **💡 Nota para Google BigQuery:** No BigQuery não existe `CREATE DATABASE`. O equivalente é o **Dataset** (Conjunto de Dados), criado com `CREATE SCHEMA`:
> ```sql
> CREATE SCHEMA IF NOT EXISTS `projeto-logistica-dados.logistica`;
> ```

---

## 🧱 2. Criação de Tabelas (DDL)

Define o nome da tabela, suas colunas, os tipos de dados e as restrições de integridade (*constraints*).

```sql
CREATE TABLE produtos (
    codigo_produto INT PRIMARY KEY,              -- Chave primária: valor único e não nulo
    descricao VARCHAR(150) NOT NULL,             -- Campo obrigatório de até 150 caracteres
    categoria VARCHAR(50),
    estoque_atual NUMERIC(10, 2) DEFAULT 0,      -- Valor padrão 0 caso não seja informado
    preco_unitario NUMERIC(10, 2) NOT NULL,
    data_cadastro DATE DEFAULT CURRENT_DATE
);
```

### Equivalência de Tipos (Relacional vs. BigQuery)

| PostgreSQL / MySQL | Google BigQuery | Uso |
| :--- | :--- | :--- |
| `INT` / `INTEGER` | `INT64` | Números inteiros (IDs, contagens) |
| `VARCHAR(n)` / `TEXT` | `STRING` | Textos e descrições |
| `NUMERIC(10, 2)` / `DECIMAL` | `NUMERIC` ou `FLOAT64` | Valores monetários e quantidades decimais |
| `DATE` | `DATE` | Datas no formato `YYYY-MM-DD` |

---

## ➕ 3. Inserção de Dados (DML)

Adiciona novas linhas na tabela. É possível inserir um registro isolado ou múltiplos registros em lote no mesmo comando.

```sql
-- Inserção em lote na tabela produtos
INSERT INTO produtos (codigo_produto, descricao, categoria, estoque_atual, preco_unitario)
VALUES
    (7312,   'OLEO SOJA LIZA 900ML PET',   'MERCEARIA',  1204.00,  8.19),
    (175843, 'ACUCAR CRISTAL GUARANI 5KG', 'MERCEARIA',     4.00, 18.29),
    (181757, 'LEITE PO ITALAC 400G SACHE', 'LATICINIOS',    0.00, 14.50),
    (22599,  'CAFE PO PILAO 250G ALMOF',   'MERCEARIA',    29.00, 16.09);
```

---

## 🗑️ 4. Exclusão de Dados (DML)

Remove registros específicos utilizando `DELETE` sempre acompanhado de `WHERE`.

```sql
-- 1. Apagar um registro específico pela chave primária (prática mais segura)
DELETE FROM produtos
WHERE codigo_produto = 181757;

-- 2. Apagar registros combinando múltiplas condições
DELETE FROM produtos
WHERE categoria = 'LATICINIOS'
  AND estoque_atual <= 0;
```

### Comparativo de Comandos Destrutivos

| Comando | O que apaga? | Mantém a estrutura? | Observação |
| :--- | :--- | :-: | :--- |
| **`DELETE FROM ... WHERE`** | Apenas as linhas filtradas | ✅ Sim | Permite filtro cirúrgico por condição. |
| **`TRUNCATE TABLE`** | Todas as linhas da tabela | ✅ Sim | Esvazia a tabela rapidamente de uma só vez. |
| **`DROP TABLE`** | Dados + estrutura da tabela | ❌ Não | Remove o objeto inteiro do banco definitivamente. |

---

## 📊 5. Geração de Relatórios e Views (DQL / DDL)

### Relatório Analítico sob Demanda (`SELECT` + `GROUP BY`)
Consolida quantidade de SKUs, volume físico, preço médio e valor financeiro imobilizado por categoria:

```sql
SELECT
    categoria,
    COUNT(codigo_produto) AS qtd_skus,
    SUM(estoque_atual) AS total_unidades,
    ROUND(AVG(preco_unitario), 2) AS preco_medio_rs,
    ROUND(SUM(estoque_atual * preco_unitario), 2) AS valor_total_estoque_rs
FROM
    produtos
WHERE
    estoque_atual > 0
GROUP BY
    categoria
ORDER BY
    valor_total_estoque_rs DESC;
```

### Relatório Automatizado (`CREATE VIEW`)
Salva a consulta como uma tabela virtual sempre atualizada, ideal para conectar diretamente a dashboards (Looker Studio, Power BI):

```sql
CREATE OR REPLACE VIEW vw_relatorio_estoque_categoria AS
SELECT
    categoria,
    COUNT(codigo_produto) AS qtd_skus,
    SUM(estoque_atual) AS total_unidades,
    ROUND(SUM(estoque_atual * preco_unitario), 2) AS valor_total_estoque_rs
FROM
    produtos
GROUP BY
    categoria;

-- Consulta diária simplificada a partir da View criada:
SELECT * FROM vw_relatorio_estoque_categoria;
```

---

## ⚠️ Armadilhas Comuns

- **Nunca rode `DELETE` sem `WHERE`:** Em bancos relacionais tradicionais (PostgreSQL, MySQL, Oracle), omitir o `WHERE` apaga todas as linhas da tabela sem pedir confirmação. *Dica de segurança: rode um `SELECT` com o mesmo `WHERE` antes para conferir exatamente quais linhas serão apagadas.*
- **`DELETE` no BigQuery:** O BigQuery exige a cláusula `WHERE` por segurança. Para limpar todas as linhas de uma tabela lá, é necessário escrever explicitamente `DELETE FROM tabela WHERE TRUE;`.
- **Ordem das colunas no `INSERT`:** Os valores dentro de `VALUES (...)` devem respeitar exatamente a mesma ordem e o mesmo tipo de dado das colunas listadas no `INSERT INTO`.
- **View não duplica dados:** Uma `VIEW` armazena apenas a consulta SQL, não uma cópia física da tabela. Sempre que os dados da tabela original mudarem, a View refletirá os novos valores automaticamente.

---

## ➡️ Navegação

- [⬅️ Módulo Anterior: 07 — Window Functions](../07-window-functions/)
- [🏠 Índice Principal](../README.md)
- [Próximo Módulo: 09 — Performance e Dialetos ➡️](../09-performance-e-dialetos/)
