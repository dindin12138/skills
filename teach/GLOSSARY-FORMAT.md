# [STATE] GLOSSARY.md Format

`[STATE] GLOSSARY.md` is the single durable reference artifact in this NotebookLM notebook. It combines **canonical terminology** with **compressed quick-reference sheets** (cheat sheets, syntax, formulas, workflows, decision rules). All lessons, quizzes, and learning records must adhere to its terminology.

## Template

```md
# {Topic} Glossary & Quick Reference

{1–2 sentence description of the domain this reference covers.}

## Terms

**{Canonical Term}**:
{1–2 sentence tight definition of what the term IS, using existing glossary terms where possible.}
_Avoid_: {Loose aliases or misleading synonyms}
_Source_: {Exact NotebookLM source title & section, if applicable}

**{Another Term}**:
{Tight definition.}
_Avoid_: {…}

## Quick Reference

### {Reference Cluster — e.g., Core Syntax / Formulas / Decision Rules / Workflows}
- **{Compact Rule or Pattern Name}**: `{concise formula, snippet, or step sequence}` — {when to use it}.
- **{Another Pattern}**: {compressed takeaway}.
```

## Rules

- **Earn every entry.** Add a term or quick-reference item **only after the user has demonstrated understanding**. This is a record of compressed mastery, not a textbook dumped upfront.
- **Be opinionated.** Pick one canonical term per concept and list weaker synonyms under `_Avoid_`.
- **Keep definitions tight.** One or two sentences. Define what the term *is*, not a tutorial on how to use it.
- **Compose with existing terms.** Once a term enters `[STATE] GLOSSARY.md`, use it inside newer definitions and all future lessons.
- **Flag ambiguities explicitly.** If a field uses a word loosely, document the workspace convention (e.g., "In this notebook, 'recall' always means retrieval recall, not classification recall.").
- **Compress reference material.** Keep `## Quick Reference` scannable—tables, short formulas, code snippets, or 3–5 step workflows that the user can review in seconds.
- **Revise in place.** As understanding deepens, sharpen or correct earlier entries rather than leaving stale definitions behind. Always output a full-file replacement block when updating.
