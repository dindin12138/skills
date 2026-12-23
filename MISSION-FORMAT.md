# [STATE] MISSION.md Format

`[STATE] MISSION.md` is the NotebookLM state source that captures _why_ the user is learning this topic. Every teaching decision—what to teach next, which notebook sources to prioritize, what gaps to fill, and which exercises to design—must trace back to this document.

## Template

```md
# Mission: {Topic}

## Why
{1–3 sentences. The concrete real-world goal the user is chasing. What changes in their life or work when they have this skill? Avoid abstract framings like "to understand X"; push for the underlying outcome.}

## Success looks like
- {A specific, observable thing the user will be able to do}
- {Another specific, observable milestone}
- {…}

## Constraints
- {Time, budget, prior commitments, tools/environment, anything that bounds the approach}

## Out of scope
- {Adjacent topics the user explicitly does not want to chase right now, protecting the zone of proximal development}
```

## Rules

- **One mission per NotebookLM notebook.** If the user wants to learn two unrelated topics, they belong in two separate notebooks.
- **Concrete over abstract.** "Ship a production RAG evaluator for my team" beats "understand LLMs." "Run a half marathon in October" beats "get fitter."
- **Push back on vagueness.** If the user cannot articulate why, interview them before generating `[STATE] MISSION.md`. A bad mission is worse than no mission.
- **Revise when reality shifts.** Missions evolve. Confirm with the user before updating `[STATE] MISSION.md`, output a full-file replacement block, and log the shift in `[STATE] LEARNING-RECORDS.md`.
- **Keep it short.** If `[STATE] MISSION.md` runs past a single screen, it has stopped being a compass and started being a syllabus.
