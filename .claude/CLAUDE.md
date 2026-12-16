# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal Data Engineering study repo: Markdown lecture notes, organized per week (`Week-NN/`). There is no application code, build, lint, or test tooling. Every deliverable is a `.md` note, so "validation" means the Markdown and Mermaid render correctly and the SQL is correct.

Project docs live in `Docs/`: `ARCHITECTURE.md` (file map), `SETUP.md` (how to view/render notes). Root `README.md` is the week-by-week learning tracker: when adding a week or a note, update its Progress table and that week's section.

## Layout and naming

- `Week-NN/` holds that week's notes, plus `Plan/` containing the week's plan image and `.docx` (reference material, not edited by Claude).
- Note filenames: `W01Lt_NN-Title_With_Underscores.md` (week, lecture number, title). Continue this scheme for new notes.

## Note conventions (follow when adding or editing notes)

- Structure: `# Title`, a `## Contents` list of anchor links, `---`, then numbered `## N. Section` headings with `### N.M` subsections. Keep the Contents list in sync with headings.
- Diagrams are Mermaid (`flowchart`), using the shared `classDef` palette: `source` (blue), `process` (amber), `store` (green), `output` (purple). Reuse these definitions rather than inventing colors.
- SQL examples are PostgreSQL-flavored. When a behavior differs by engine (e.g. `QUALIFY`, alias in `GROUP BY`, `NULL` ordering, `LIMIT`), state the engine explicitly as the existing notes do.
- Notes run a concept -> example -> "Common Errors" pattern; recurring sample tables (`orders`, `customers`) are reused across notes, so keep sample data consistent with earlier notes.
- Write in concise bullets and tables, not long prose.
