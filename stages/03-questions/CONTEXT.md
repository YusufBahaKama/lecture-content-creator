# Stage 03: Question Generation

Generate practice questions for each week's lecture notes.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../02-content/output/weeks/week-NN-notes.md` (each file) | Full file | Source content the questions must be anchored to |
| Reference | `references/question-format.md` | Full file | MCQ format, open-ended format, coding exercise format, difficulty guidance |

## Process

1. Read Week 1 notes file and generate its questions as a sample
2. Present Week 1 questions to user for format and difficulty approval; revise if needed
3. Generate questions for remaining weeks following the approved format
4. Each week: at least one MCQ, one open-ended, one coding exercise; vary difficulty
5. Write questions in the language used in the notes file; save each week as a separate file

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 1 | Week 1 questions file | Approve format and difficulty mix before remaining weeks are generated |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Anchoring | Every question can be answered using only that week's notes |
| Type coverage | All three question types (MCQ, open-ended, coding) represented each week |
| Count | 3-4 questions per week, no more |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Weekly questions | `output/weeks/week-01-questions.md` through `week-NN-questions.md` | Markdown per week, separate from notes |
