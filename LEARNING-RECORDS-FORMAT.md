# [STATE] LEARNING-RECORDS.md Format

`[STATE] LEARNING-RECORDS.md` consolidates **user teaching preferences** (top section) and **sequential, decision-grade learning records** (below). Together, they govern how you teach and how you calculate the user's Zone of Proximal Development (ZPD) across sessions.

## Template

```md
# {Topic} Learning Records

## Preferences & Working Notes
- **Lesson delivery**: {Interactive HTML preview (default) / Conversational text-only}
- **Teaching style & analogies**: {e.g., prefers concrete code examples before theory; dislikes sports analogies}
- **Pacing & constraints**: {e.g., 10-minute sessions; prefers 3-question micro-quizzes}
- **Working notes**: {Any standing tutor notes that do not belong in a learning record}

---

## Records

### 0001-{dash-case-name}
- **Date**: {YYYY-MM-DD}
- **Status**: active
- **Summary**: {1–3 sentences: what was genuinely learned, what prior knowledge was established (with depth), what misconception was corrected, or how the mission shifted—and why it changes what to teach next.}
- **Evidence**: {Optional: specific quiz answer, explanation, or real-world task demonstrating mastery.}
- **Implications**: {Optional: what this unlocks or rules out next.}

### 0002-{dash-case-name}
- **Date**: {YYYY-MM-DD}
- **Status**: active
- **Summary**: {1–3 sentences.}
```

## Numbering

Scan `## Records` in `[STATE] LEARNING-RECORDS.md` for the highest existing `NNNN` number and increment by one (`0001`, `0002`, `0003`, …).

## When to Append a Learning Record

Append a record **only** when one of the following is true:
1. **Verified mastery of something non-trivial**: Evidence the user can apply or explain the concept correctly—not mere exposure.
2. **Disclosed prior knowledge**: The user states "I already know X." Record it along with the **claimed depth** so future sessions do not re-teach it.
3. **Corrected misconception**: The user held a false mental model and now sees why it was wrong. High-value signal for future ZPD and interleaving.
4. **Mission shift**: Learning changed what the user cares about. Cross-reference `[STATE] MISSION.md` and update it too.

### What Does NOT Qualify
- Topics that were merely read or covered without demonstrated retrieval.
- Definitions already captured in `[STATE] GLOSSARY.md` (do not duplicate).
- Session-by-session diaries or activity logs.

## Supersession

When a later insight contradicts or refines an earlier record, **do not delete the old record**. Update its status line to `- **Status**: superseded by LR-NNNN` (outputting a full-file replacement block) and append the new record. The evolution of understanding is high-value pedagogical signal.

## Write-Back Mode
- Use **full-file replacement** when the file is short, or when editing `## Preferences & Working Notes` or marking an older record as `superseded`.
- Use an **Append to Bottom** block once the record list is long and you are only adding a new `### 000N-...` entry.
