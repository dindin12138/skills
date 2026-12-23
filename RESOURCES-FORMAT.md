# [STATE] RESOURCES.md Format

`[STATE] RESOURCES.md` is the curated, trust-filtered source index for this NotebookLM notebook. It separates **sources already imported into NotebookLM** from **external links & communities**, and explicitly tracks **Gaps** against `[STATE] MISSION.md`.

## Template

```md
# {Topic} Resources

## NotebookLM Sources (Imported)
- **{Exact NotebookLM Source Title}** (Type: Paper / Book / Official Docs / Video / Notes | Trust: High / Medium)
  Covers: {1-line summary of scope}. Use for: {specific mission areas or concepts to ground here}.
- **{Exact NotebookLM Source Title}** (Type: … | Trust: …)
  Covers: {…}. Use for: {…}.

## External Knowledge Sources (Not Yet Imported)
- [{Title} by {Author/Org}](https://example.com) (Trust: High)
  Covers: {…}. Use for: {…}. _Suggested for NotebookLM import: Yes / No._

## Wisdom (Communities)
- [{Community Name}](https://example.com)
  High-signal practitioner community. Use for: {code/programme critique, edge cases, real-world trade-offs}.
- _Community preference_: {Optional — note here if the user opted out of communities so future sessions respect it.}

## Gaps
- **{Missing Mission Area}**: Current notebook sources do not cover {specific gap}. Needed: {type of primary source to find or import}.
```

## Rules

- **Audit NotebookLM first.** When initializing or when new files are added to the notebook, inventory all non-`[STATE]` sources here before searching the web.
- **High-trust only.** Prefer primary sources, official documentation, peer-reviewed papers, recognized experts, and well-moderated communities. Exclude marketing dressed as education.
- **Annotate every entry.** Always include what it covers, when to reach for it, and its trust level.
- **Exact source naming.** Under `## NotebookLM Sources (Imported)`, use the exact source titles shown in NotebookLM so citations in lessons are immediately traceable.
- **Surface gaps explicitly.** Keep `## Gaps` tied directly to `[STATE] MISSION.md` to drive targeted web search or future source uploads.
- **Prune ruthlessly.** Remove sources that prove shallow, outdated, or off-mission. Always output a full-file replacement block when updating `[STATE] RESOURCES.md`.
