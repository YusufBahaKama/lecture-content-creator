# Ders Notu Uretici

Generate weekly lecture notes and practice questions for any university course.

## Folder Map

```
ders-notu-uretici/
├── CLAUDE.md              (you are here)
├── CONTEXT.md             (start here for task routing)
├── setup/
│   └── questionnaire.md   (onboarding -- run once to set defaults)
└── stages/
    ├── 01-intake/         (collect course parameters and build syllabus)
    ├── 02-content/        (generate weekly lecture notes)
    └── 03-questions/      (generate practice questions for each week)
```

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run onboarding questionnaire |
| `status` | Show pipeline completion for all stages |

### How `status` works

Scan `stages/*/output/` folders. For each stage, if the output folder contains files other than .gitkeep, the stage is COMPLETE. Otherwise PENDING. Render:

```
Pipeline Status: ders-notu-uretici

  [01-intake]  -->  [02-content]  -->  [03-questions]
    STATUS              STATUS             STATUS
```

## Routing

| Task | Go To |
|------|-------|
| Collect parameters and build syllabus | `stages/01-intake/CONTEXT.md` |
| Generate weekly lecture notes | `stages/02-content/CONTEXT.md` |
| Generate questions for each week | `stages/03-questions/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Intake & syllabus | `stages/01-intake/references/intake-questions.md`, `stages/01-intake/references/syllabus-format.md` | `stages/02-content/`, `stages/03-questions/` |
| Content generation | `stages/01-intake/output/syllabus.md`, `stages/02-content/references/lecture-format.md` | `stages/01-intake/references/`, `stages/03-questions/` |
| Question generation | relevant `stages/02-content/output/weeks/` files, `stages/03-questions/references/question-format.md` | `stages/01-intake/`, `stages/02-content/references/` |

## Stage Handoffs

Each stage writes its output to its own `output/` folder. The next stage reads from there. If you edit an output file, the next stage picks up your edits.
