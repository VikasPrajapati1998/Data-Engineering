# Data Engineering

A week-by-week tracker of my Data Engineering learning. The learning content is provided by my Senior; each week's material and my notes live in their own folder.

## How This Repo Is Organized

```text
Data-Engineering/
├── README.md        # This tracker
├── Week-01/          # Notes and material for Week 1
├── Week-02/          # Added when Week 2 starts
└── ...
```

- One directory per week, named `Week-NN` (zero-padded).
- Each week folder holds everything I read or learn that week: lecture notes (`W0NLt_NN-Title.md`) and the week's plan in `Plan/`.

## Progress

| Week | Focus | Notes | Status |
|---|---|---|---|
| 1 | Data Engineering Foundations + SQL | [Week-01](Week-01/) | In progress |

## Week 1: Data Engineering Foundations + SQL

| # | Note | Topics |
|---|---|---|
| 01 | [Data Engineering Foundations](Week-01/W01Lt_01-Data_Engineering_Foundations_SQL.md) | OLTP vs OLAP, ETL vs ELT, batch vs stream, data lake / warehouse / lakehouse, medallion architecture |
| 02 | [Logical Query Order](Week-01/W01Lt_02-Logical_Query_Order.md) | SQL evaluation order, why aliases and window functions are restricted in some clauses |
| 03 | [NULL Semantics](Week-01/W01Lt_03-NULL_Semantics.md) | Three-valued logic, `COUNT(*)` vs `COUNT(col)`, NULLs in joins and `NOT IN` |

Week plan: [image](Week-01/Plan/Week-01-Plan.png) · [document](Week-01/Plan/Week_01_DE_Foundations_SQL.docx)

## Adding a New Week

1. Create `Week-NN/` and add the notes.
2. Add a row to the **Progress** table.
3. Add a section like the one above listing that week's notes and topics.
