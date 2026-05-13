# Ders Notu Uretici

Generate weekly lecture notes and practice questions for any university course.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Collect parameters and build syllabus | `stages/01-intake/CONTEXT.md` | Gather course parameters and produce an approved week-by-week syllabus |
| Generate weekly lecture notes | `stages/02-content/CONTEXT.md` | Write lecture notes with code examples and pseudocode for each week |
| Generate practice questions | `stages/03-questions/CONTEXT.md` | Generate 3-4 mixed questions per week anchored to the lecture content |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Approved syllabus | `stages/01-intake/output/syllabus.md` | Per-run parameters header and week-by-week topic breakdown |
