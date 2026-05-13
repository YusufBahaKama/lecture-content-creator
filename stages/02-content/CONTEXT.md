# Stage 02: Lecture Content Generation

Generate weekly lecture notes for each week in the approved syllabus.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-intake/output/syllabus.md` | Full file | Week topics, scope notes, and per-run parameters |
| Reference | `references/lecture-format.md` | Full file | Section structure, code conventions, pseudocode style, depth guide |

## Process

1. Read the approved syllabus and extract per-run parameters from the header
2. Generate Week 1 notes as a format sample
3. Present Week 1 to user for format approval; revise if needed
4. Generate remaining weeks following the approved format
5. Each week: write overview, core concept sections, code examples, pseudocode, and summary for approximately 2 hours of effective content

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Week 1 notes file | Approve format or request changes before remaining weeks are generated |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Content depth | Each week covers the scoped topic with enough detail for a 2-hour lecture |
| Code quality | Every code example is syntactically correct in the language from the syllabus header |
| Language consistency | All prose is written in the language specified in the syllabus header |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Weekly lecture notes | `output/weeks/week-01-notes.md` through `week-NN-notes.md` | Markdown per week |
