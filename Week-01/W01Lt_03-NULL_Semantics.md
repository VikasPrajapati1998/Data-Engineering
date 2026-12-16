# SQL NULL Semantics

## Contents

1. [What is NULL?](#1-what-is-null)
2. [Sample Data](#2-sample-data)
3. [Three-Valued Logic](#3-three-valued-logic)
4. [COUNT(*) vs COUNT(col)](#4-count-vs-countcol)
5. [NULLs in Join Keys](#5-nulls-in-join-keys)
6. [NULLs in NOT IN](#6-nulls-in-not-in)
7. [Common Errors](#7-common-errors)

---

## 1. What is NULL?

- `NULL` means **unknown or missing**. It is not 0, not an empty string and not `FALSE`.
- **Any comparison or arithmetic with `NULL` gives `NULL`.** The only test is `IS NULL` / `IS NOT NULL`.

| Expression | Result |
|---|---|
| `NULL = NULL` | `NULL` |
| `NULL <> 5` | `NULL` |
| `NULL IS NULL` | `TRUE` |
| `5 + NULL` | `NULL` |
| `'a' \|\| NULL` | `NULL` |

---

## 2. Sample Data

```sql
CREATE TABLE departments (dept_id INTEGER, dept_name TEXT);
CREATE TABLE employees (id SERIAL PRIMARY KEY, name TEXT, dept_id INTEGER, salary INTEGER, bonus INTEGER);

INSERT INTO departments VALUES (1,'IT'), (2,'HR'), (3,'Finance'), (4,'Admin'), (NULL,'Unassigned');

INSERT INTO employees (name, dept_id, salary, bonus) VALUES
    ('Amit',  1,    60000, 5000),
    ('Priya', 1,    80000, NULL),
    ('Rahul', 2,    90000, 7000),
    ('Sneha', 3,    40000, NULL),
    ('Zoya',  NULL, 30000, NULL);
```

---

## 3. Three-Valued Logic

SQL has three results, not two: **`TRUE`, `FALSE` and `UNKNOWN`** (shown as `NULL`). Any comparison with `NULL` is `UNKNOWN`.

### 3.1 What happens to UNKNOWN

```mermaid
flowchart LR
    E["Condition<br/>bonus above 5000"] --> T["TRUE"] --> K["Row kept"]
    E --> F["FALSE"] --> D["Row dropped"]
    E --> U["UNKNOWN<br/>bonus is NULL"] --> D

    classDef q fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    classDef no fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    classDef un fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    class E q
    class T,K ok
    class F,D no
    class U un
```

| Clause | Keeps a row when | Effect of `UNKNOWN` |
|---|---|---|
| `WHERE`, `HAVING` | Condition is `TRUE` | Dropped |
| `JOIN ... ON` | Condition is `TRUE` | No match |
| `CASE WHEN` | Condition is `TRUE` | Moves to next branch / `ELSE` |
| `CHECK` constraint | Condition is **not `FALSE`** | Accepted |

### 3.2 Truth tables

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE |
| TRUE | UNKNOWN | UNKNOWN | **TRUE** |
| FALSE | UNKNOWN | **FALSE** | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

| A | NOT A |
|---|---|
| TRUE | FALSE |
| FALSE | TRUE |
| UNKNOWN | **UNKNOWN** |

- `FALSE AND anything` is `FALSE`, and `TRUE OR anything` is `TRUE`. In every other case, `UNKNOWN` spreads.

### 3.3 The WHERE trap

```mermaid
flowchart LR
    ALL["5 employees"] --> A["bonus above 5000<br/>Rahul"]
    ALL --> B["bonus 5000 or below<br/>Amit"]
    ALL --> N["bonus is NULL<br/>Priya, Sneha, Zoya<br/>fail BOTH conditions"]

    classDef a fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef g fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    classDef r fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    class ALL a
    class A,B g
    class N r
```

- `bonus > 5000` and `bonus <= 5000` together return only 2 of the 5 rows.
- Fix: test for `NULL` explicitly.

```sql
SELECT name, bonus FROM employees WHERE bonus <= 5000 OR bonus IS NULL;   -- Amit, Priya, Sneha, Zoya
```

### 3.4 NULL-safe tools

| Tool | Purpose | Example |
|---|---|---|
| `IS DISTINCT FROM` | NULL-safe `<>` (never `UNKNOWN`) | `bonus IS DISTINCT FROM 5000` |
| `IS NOT DISTINCT FROM` | NULL-safe `=` (two `NULL`s are equal) | `a IS NOT DISTINCT FROM b` |
| `COALESCE(a, b, ...)` | First non-`NULL` value | `salary + COALESCE(bonus, 0)` |
| `NULLIF(a, b)` | `NULL` if `a = b`, else `a` | `x / NULLIF(y, 0)` |

- Without `COALESCE`, `salary + bonus` is `NULL` for Priya, Sneha and Zoya.

### 3.5 NULLs elsewhere

| Place | Behaviour |
|---|---|
| `GROUP BY` | All `NULL`s form **one group** |
| `DISTINCT` | All `NULL`s collapse into **one row** |
| `ORDER BY` | PostgreSQL sorts `NULL` as the largest value (last in `ASC`) |
| `UNIQUE` constraint | PostgreSQL allows multiple `NULL`s |

- `GROUP BY` and `DISTINCT` treat `NULL`s as equal, even though `NULL = NULL` is not true.

---

## 4. COUNT(*) vs COUNT(col)

```mermaid
flowchart LR
    R["5 rows<br/>bonus: 5000, NULL, 7000, NULL, NULL"] --> C1["COUNT(*)<br/>5"]
    R --> C2["COUNT(bonus)<br/>2"]
    R --> C3["SUM(bonus)<br/>12000"]
    R --> C4["AVG(bonus)<br/>12000 / 2 = 6000"]
    R --> C5["AVG(COALESCE(bonus, 0))<br/>12000 / 5 = 2400"]

    classDef a fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef b fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef c fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    class R a
    class C1 b
    class C2,C3,C4,C5 c
```

| Expression | Counts |
|---|---|
| `COUNT(*)` | All rows, including rows with `NULL`s |
| `COUNT(col)` | Rows where `col` is **not `NULL`** |
| `COUNT(DISTINCT col)` | Distinct non-`NULL` values |

- **Every aggregate except `COUNT(*)` ignores `NULL`.**
- `AVG` divides by the number of non-`NULL` values, so `NULL` is not treated as 0. Use `AVG(COALESCE(col, 0))` for that.
- `COUNT(DISTINCT dept_id)` is 3, not 4: Zoya's `NULL` is not counted.
- With no non-`NULL` values, `SUM` / `AVG` / `MIN` / `MAX` return `NULL`, but `COUNT` returns `0`. Use `COALESCE(SUM(x), 0)` when a number is required.

---

## 5. NULLs in Join Keys

**A `NULL` key never matches anything, not even another `NULL`**, because `NULL = NULL` is `UNKNOWN`.

```mermaid
flowchart LR
    Z["Zoya<br/>dept_id = NULL"] -. "NULL = NULL is UNKNOWN" .-> U["Unassigned<br/>dept_id = NULL"]
    Z -->|"JOIN with ="| X["No match"]
    Z -->|"IS NOT DISTINCT FROM"| M["Matches Unassigned"]

    classDef a fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef r fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    classDef g fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    class Z,U a
    class X r
    class M g
```

| Join condition | Zoya's row |
|---|---|
| `INNER JOIN ... ON e.dept_id = d.dept_id` | Lost |
| `LEFT JOIN ... ON e.dept_id = d.dept_id` | Kept, `dept_name` = `NULL` |
| `JOIN ... ON e.dept_id IS NOT DISTINCT FROM d.dept_id` | Matched with `Unassigned` |
| `FULL JOIN ... ON e.dept_id = d.dept_id` | Zoya and `Unassigned` appear as **two separate rows**, each padded with `NULL` |

- A `NULL` foreign key normally means "no parent", so not matching is usually correct.
- Use `LEFT JOIN` when rows with `NULL` keys must not disappear.
- Use `IS NOT DISTINCT FROM` only if `NULL` must match `NULL`. It can stop the database from using a normal index.

---

## 6. NULLs in NOT IN

`x NOT IN (1, 2, NULL)` is shorthand for a chain of `AND`s:

```mermaid
flowchart LR
    A["x NOT IN (1, 2, NULL)"] --> B["x <> 1 AND x <> 2 AND x <> NULL"] --> C["TRUE AND TRUE AND UNKNOWN"] --> D["UNKNOWN"] --> E["Row dropped<br/>never TRUE"]

    classDef a fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef p fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef r fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    class A a
    class B,C,D p
    class E r
```

| Expression | Result |
|---|---|
| `x IN (1, NULL)` | `TRUE` if `x = 1`, otherwise `NULL` |
| `x NOT IN (1, NULL)` | `FALSE` if `x = 1`, otherwise `NULL` (never `TRUE`) |

```sql
SELECT name FROM employees WHERE dept_id NOT IN (1, 2);          -- Sneha
SELECT name FROM employees WHERE dept_id NOT IN (1, 2, NULL);    -- 0 rows

-- "Departments with no employees": 0 rows, because Zoya's NULL dept_id is in the subquery
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);
```

It is a silent bug: no error, rows just go missing.

### Safe alternatives

```sql
-- 1. NOT EXISTS (preferred)             -> Admin, Unassigned
SELECT dept_name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);

-- 2. Anti-join                          -> Admin, Unassigned
SELECT d.dept_name FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.id IS NULL;

-- 3. Filter NULLs out of the subquery   -> Admin
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees WHERE dept_id IS NOT NULL);
```

| Method | `NULL` in subquery | `NULL` on the left side (`Unassigned`) |
|---|---|---|
| `NOT IN (subquery)` | Returns nothing | Row dropped |
| `NOT IN` + `IS NOT NULL` filter | Safe | Row dropped |
| `NOT EXISTS` | Safe | Row kept |
| `LEFT JOIN ... IS NULL` | Safe | Row kept |

```mermaid
flowchart TD
    Q["Need rows with no match"] --> N{"Can the subquery<br/>column be NULL?"}
    N -->|"No, column is NOT NULL"| I["NOT IN is safe"]
    N -->|"Yes or unsure"| E["Use NOT EXISTS<br/>or LEFT JOIN ... IS NULL"]

    classDef q fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    classDef d fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    class Q q
    class N d
    class I,E ok
```

---

## 7. Common Errors

| Mistake | Why it fails | Fix |
|---|---|---|
| `WHERE col = NULL` | Result is always `UNKNOWN` | `WHERE col IS NULL` |
| `WHERE col <> 5` expecting `NULL` rows | `NULL <> 5` is `UNKNOWN`, row dropped | `col <> 5 OR col IS NULL`, or `IS DISTINCT FROM 5` |
| `salary + bonus` with a `NULL` bonus | Whole expression becomes `NULL` | `salary + COALESCE(bonus, 0)` |
| `COUNT(col)` to count rows | Skips `NULL`s | `COUNT(*)` |
| `AVG(col)` when `NULL` should mean 0 | `NULL`s are left out of the divisor | `AVG(COALESCE(col, 0))` |
| `SUM(col)` returning `NULL` | No non-`NULL` values | `COALESCE(SUM(col), 0)` |
| `NOT IN (subquery)` on a nullable column | One `NULL` removes every row | `NOT EXISTS` |
| Joining on a nullable key | `NULL` keys never match | `LEFT JOIN`, or `IS NOT DISTINCT FROM` |
