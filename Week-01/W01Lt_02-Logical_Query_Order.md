# SQL Logical Query Order

## Contents

1. [Logical Order](#1-logical-order)
2. [What Each Step Does](#2-what-each-step-does)
3. [Flow](#3-flow)
4. [Worked Example](#4-worked-example)
5. [What the Order Explains](#5-what-the-order-explains)
6. [Common Errors](#6-common-errors)

---

## 1. Logical Order

SQL is **written** in one order but **evaluated** in another.

**Written order:** `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`

**Logical order:**

```
FROM → WHERE → GROUP BY → HAVING → WINDOW → SELECT → DISTINCT → ORDER BY → LIMIT
```

- This is the order in which the database *logically* evaluates each clause.
- The optimizer may physically run the query differently, but the result must match this order.
- `JOIN ... ON` is part of `FROM`, so joins run first.
- **Golden rule: each step can only see what earlier steps produced.** Every restriction in this note follows from it.

---

## 2. What Each Step Does

| # | Clause | Works on | What it does |
|---|---|---|---|
| 1 | `FROM` / `JOIN` | Tables | Picks the tables and joins them into one row set |
| 2 | `WHERE` | Rows | Filters individual rows before grouping |
| 3 | `GROUP BY` | Rows | Groups the remaining rows |
| 4 | `HAVING` | Groups | Filters groups using aggregate results |
| 5 | Window functions | Rows after grouping | Calculate `OVER (...)` values (rank, running total) |
| 6 | `SELECT` | Columns | Computes expressions and creates aliases |
| 7 | `DISTINCT` | Result rows | Removes duplicate rows |
| 8 | `ORDER BY` | Result rows | Sorts the result |
| 9 | `LIMIT` / `OFFSET` / `FETCH` | Result rows | Keeps only the requested rows |

---

## 3. Flow

```mermaid
flowchart LR
    A["1. FROM / JOIN"] --> B["2. WHERE"] --> C["3. GROUP BY"] --> D["4. HAVING"] --> E["5. WINDOW"] --> F["6. SELECT"] --> G["7. DISTINCT"] --> H["8. ORDER BY"] --> I["9. LIMIT"]

    classDef source fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef process fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef store fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    classDef output fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#0f172a
    class A source
    class B,C,D,E process
    class F,G store
    class H,I output
```

Row count at each stage (using the worked example in section 4):

```mermaid
flowchart LR
    R1["FROM<br/>8 rows"] -->|"WHERE salary above 30000"| R2["7 rows"] -->|"GROUP BY dept"| R3["3 groups"] -->|"HAVING COUNT 2 or more"| R4["3 groups"] -->|"ORDER BY + LIMIT 2"| R5["2 rows"]

    classDef s1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef s2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef s3 fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#0f172a
    class R1 s1
    class R2,R3,R4 s2
    class R5 s3
```

Where a `SELECT` alias exists:

```mermaid
flowchart LR
    subgraph NO["Alias does NOT exist yet"]
        direction LR
        A["FROM"] --> B["WHERE"] --> C["GROUP BY"] --> D["HAVING"] --> E["WINDOW"]
    end
    F["SELECT<br/>creates aliases"]
    subgraph YES["Alias can be used"]
        direction LR
        H["ORDER BY"] --> I["LIMIT"]
    end
    NO --> F --> YES

    classDef bad fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    classDef mid fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef good fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    class A,B,C,D,E bad
    class F mid
    class H,I good
```

---

## 4. Worked Example

Table used:

```sql
CREATE TABLE employees (
    id     SERIAL PRIMARY KEY,
    name   TEXT,
    dept   TEXT,
    salary INTEGER
);

INSERT INTO employees (name, dept, salary) VALUES
    ('Amit',   'IT',      60000),
    ('Priya',  'IT',      80000),
    ('Rahul',  'IT',      90000),
    ('Sneha',  'HR',      40000),
    ('Vikram', 'HR',      45000),
    ('Anjali', 'Finance', 70000),
    ('Karan',  'Finance', 75000),
    ('Neha',   'Finance', 20000);
```

Query:

```sql
SELECT   dept,
         COUNT(*)    AS emp_count,
         AVG(salary) AS avg_salary
FROM     employees
WHERE    salary > 30000
GROUP BY dept
HAVING   COUNT(*) >= 2
ORDER BY avg_salary DESC
LIMIT    2;
```

Step by step:

| Step | Clause | Result |
|---|---|---|
| 1 | `FROM employees` | All 8 rows |
| 2 | `WHERE salary > 30000` | Neha (20000) is removed, 7 rows left |
| 3 | `GROUP BY dept` | 3 groups: IT (3), HR (2), Finance (2) |
| 4 | `HAVING COUNT(*) >= 2` | All 3 groups pass |
| 5 | Window | None in this query |
| 6 | `SELECT` | Computes `emp_count` and `avg_salary` per group |
| 7 | `DISTINCT` | Not used |
| 8 | `ORDER BY avg_salary DESC` | IT (76666), Finance (72500), HR (42500) |
| 9 | `LIMIT 2` | IT and Finance |

Final output:

| dept | emp_count | avg_salary |
|---|---|---|
| IT | 3 | 76666.67 |
| Finance | 2 | 72500 |

---

## 5. What the Order Explains

### 5.1 `FROM` / `JOIN`

| Join | Rows returned |
|---|---|
| `INNER JOIN` | Only rows that match on both sides |
| `LEFT JOIN` | All left rows, plus matches from the right (`NULL` if none) |
| `RIGHT JOIN` | All right rows, plus matches from the left |
| `FULL JOIN` | All rows from both sides |
| `CROSS JOIN` | Every left row paired with every right row |

**`ON` vs `WHERE` in an outer join.** `ON` runs inside `FROM`; `WHERE` runs after it. The same condition gives different results:

```mermaid
flowchart LR
    subgraph ONB["Condition in ON"]
        direction LR
        O1["Match on key AND salary above 70000"] --> O2["LEFT JOIN pads unmatched rows with NULL"] --> O3["Admin, HR kept"]
    end
    subgraph WHB["Condition in WHERE"]
        direction LR
        W1["Match on key"] --> W2["LEFT JOIN pads unmatched rows with NULL"] --> W3["WHERE removes NULL rows"] --> W4["Admin, HR lost"]
    end
    ONB ~~~ WHB
```

```sql
-- departments: IT, HR, Finance, Admin
SELECT d.dept, e.name FROM departments d
LEFT JOIN employees e ON e.dept = d.dept AND e.salary > 70000;     -- Condition in ON

SELECT d.dept, e.name FROM departments d
LEFT JOIN employees e ON e.dept = d.dept WHERE e.salary > 70000;   -- Condition in WHERE
```

| Condition in `ON` | | Condition in `WHERE` | |
|---|---|---|---|
| Admin | NULL | Finance | Karan |
| Finance | Karan | IT | Priya |
| HR | NULL | IT | Rahul |
| IT | Priya | | |
| IT | Rahul | | |

- With `WHERE`, the padded `NULL` rows fail the condition, so the `LEFT JOIN` behaves like an `INNER JOIN`.
- For `INNER JOIN`, `ON` and `WHERE` give the same result.

### 5.2 `WHERE` vs `HAVING`

- `WHERE` runs **before** grouping, so it cannot use aggregates.
- `HAVING` runs **after** grouping, so it can.

```sql
-- Filter rows: WHERE
SELECT dept, COUNT(*) FROM employees WHERE salary > 30000 GROUP BY dept;

-- Filter groups: HAVING
SELECT dept, COUNT(*) FROM employees GROUP BY dept HAVING COUNT(*) >= 2;
```

### 5.3 `GROUP BY` rules

- After `GROUP BY`, one output row represents a whole group, not one employee.
- Every `SELECT` column must be in `GROUP BY` or inside an aggregate.
- All `NULL` values fall into **one group**.

```sql
SELECT dept, name, COUNT(*) FROM employees GROUP BY dept;
-- ERROR: column "employees.name" must appear in the GROUP BY clause
--        or be used in an aggregate function
```

`GROUP BY` collapses rows; a window function (5.5) keeps them:

```mermaid
flowchart LR
    IN["3 input rows<br/>IT 60000<br/>IT 80000<br/>HR 40000"]
    IN --> G["GROUP BY dept<br/>SUM(salary)"] --> GO["2 rows<br/>IT 140000<br/>HR 40000"]
    IN --> W["SUM(salary) OVER<br/>(PARTITION BY dept)"] --> WO["3 rows<br/>IT 60000 140000<br/>IT 80000 140000<br/>HR 40000 40000"]

    classDef a fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef b fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef c fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    class IN a
    class G,W b
    class GO,WO c
```

### 5.4 Column aliases

- Aliases are created in `SELECT` (step 6).
- Clauses **before** it (`WHERE`, `HAVING`) cannot use them.
- Clauses **after** it (`ORDER BY`) can.
- `GROUP BY` is also before `SELECT`. Standard SQL does not allow an alias there, but PostgreSQL does (`GROUP BY d`) as an extension. Do not rely on it in other databases.

```sql
-- Works: ORDER BY runs after SELECT
SELECT dept, AVG(salary) AS avg_sal FROM employees GROUP BY dept ORDER BY avg_sal;

-- Fails: WHERE runs before SELECT
SELECT salary * 12 AS annual FROM employees WHERE annual > 500000;
-- ERROR: column "annual" does not exist
```

### 5.5 Window functions

- Window functions calculate values across related rows **without collapsing them**. Every input row stays in the output.
- They run after `GROUP BY` / `HAVING` and **before** `SELECT` finishes, so they cannot appear in `WHERE`, `GROUP BY` or `HAVING`.
- Syntax: `function() OVER (PARTITION BY col ORDER BY col)`. `PARTITION BY` is like `GROUP BY`, but keeps every row.

| Function | Result for salaries 90, 80, 80, 60 | Meaning |
|---|---|---|
| `ROW_NUMBER()` | 1, 2, 3, 4 | Unique number; ties broken arbitrarily |
| `RANK()` | 1, 2, 2, 4 | Ties share a rank, next rank is skipped |
| `DENSE_RANK()` | 1, 2, 2, 3 | Ties share a rank, no gap |
| `LAG()` / `LEAD()` | Previous / next row's value | Compare with neighbouring rows |
| `SUM() OVER (ORDER BY ...)` | Running total | Cumulative value up to the current row |

- With `ORDER BY` inside `OVER`, the default frame is "first row of the partition up to the current row", which gives a running total. Without it, the frame is the whole partition.

**Filtering on a window result.** `WHERE` runs before windows, so compute the window in a subquery or CTE and filter outside:

```mermaid
flowchart LR
    I["Inner query<br/>RANK() OVER (...) AS rnk"] --> O["Outer query<br/>WHERE rnk = 1"]

    classDef p fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef o fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    class I p
    class O o
```

```sql
-- Top earner per department
SELECT *
FROM (
    SELECT name, dept, salary,
           RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 1;
```

- Some engines (Snowflake, BigQuery, Databricks) offer `QUALIFY` to filter on window results directly. **PostgreSQL does not.**

### 5.6 Aggregates inside window functions

- `GROUP BY` runs before window functions, so a window can use aggregate results.

```sql
SELECT dept,
       SUM(salary)                       AS dept_total,
       RANK() OVER (ORDER BY SUM(salary) DESC) AS dept_rank
FROM employees
GROUP BY dept;
```

### 5.7 `DISTINCT`, `ORDER BY` and `LIMIT`

- `DISTINCT` runs after `SELECT`, so it removes duplicates from the final columns. All `NULL`s collapse into one row.
- `ORDER BY` runs after `DISTINCT`, so with `SELECT DISTINCT` you can only sort by columns that are in the select list.
- `LIMIT` runs last, so it cuts rows after sorting. This is why "top N" needs `ORDER BY` + `LIMIT`.

```sql
SELECT DISTINCT dept FROM employees ORDER BY salary;
-- ERROR: for SELECT DISTINCT, ORDER BY expressions must appear in select list
```

**`NULL` ordering (PostgreSQL):** `NULL` is treated as the largest value.

| Sort | Order of 1, NULL, 3 |
|---|---|
| `ORDER BY x` (ASC) | 1, 3, NULL |
| `ORDER BY x DESC` | NULL, 3, 1 |
| `ORDER BY x NULLS FIRST` | NULL, 1, 3 |

**Row limiting syntax:**

| Syntax | Meaning |
|---|---|
| `LIMIT 3 OFFSET 2` | Skip 2 rows, return 3 (PostgreSQL, MySQL, SQLite) |
| `OFFSET 2 ROWS FETCH FIRST 3 ROWS ONLY` | Same, SQL standard |
| `FETCH FIRST 2 ROWS WITH TIES` | Also includes rows tied with the last one (needs `ORDER BY`) |

---

## 6. Common Errors

| Mistake | Why it fails | Fix |
|---|---|---|
| `WHERE COUNT(*) > 1` | `WHERE` runs before grouping | Use `HAVING COUNT(*) > 1` |
| `WHERE alias = ...` | Alias is created later in `SELECT` | Repeat the expression, or use a subquery / CTE |
| `WHERE RANK() OVER (...) = 1` | Window runs after `WHERE` | Wrap in subquery / CTE, then filter |
| `HAVING` without aggregate, used as a row filter | Works, but is slower and misleading | Move the condition to `WHERE` |
| Selecting a non-grouped column | `GROUP BY` leaves one row per group | Add it to `GROUP BY` or aggregate it |
| Outer-join filter in `WHERE` | Removes the padded `NULL` rows | Move the condition to `ON` |
| `SELECT DISTINCT a ... ORDER BY b` | `b` is gone after `DISTINCT` | Put `b` in the select list |
| `LIMIT` without `ORDER BY` | Row order is not guaranteed | Add `ORDER BY` |
