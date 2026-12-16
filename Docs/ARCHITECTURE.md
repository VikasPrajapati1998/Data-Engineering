# ARCHITECTURE

Study-notes repository; no executable code or entry points.

```text
Data-Engineering/
├── README.md                 # Week-by-week learning tracker
├── .claude/                  # Claude workspace
│   ├── CLAUDE.md             # Guidance for Claude Code: conventions and note format
│   └── .claudeignore         # Files Claude should not read into context
├── Docs/                     # Project docs
│   ├── ARCHITECTURE.md       # This file: project structure
│   └── SETUP.md              # How to view/render the notes
└── Week-01/                   # Week 1: Data Engineering foundations + SQL
    ├── Plan/
    │   ├── Week-01-Plan.png                    # Week plan overview image
    │   └── Week_01_DE_Foundations_SQL.docx     # Week plan document
    ├── W01Lt_01-Data_Engineering_Foundations_SQL.md  # OLTP/OLAP, ETL/ELT, batch/stream, lake/warehouse/lakehouse, medallion
    ├── W01Lt_02-Logical_Query_Order.md                # SQL logical evaluation order and resulting restrictions
    └── W01Lt_03-NULL_Semantics.md                     # NULL, three-valued logic, COUNT, joins, NOT IN
```

Notes are standalone; they share sample tables (`orders`, `customers`) and the Mermaid `classDef` palette but do not link to each other.
