# Question Format

How to structure each week's questions file.

---

## File Header

```markdown
# Week N: [Title] -- Questions

**Source:** `../../../02-content/output/weeks/week-N-notes.md`
```

---

## Question Types

### Multiple Choice (MCQ)

```markdown
**Q1 (MCQ):** [Question text]

a) [Option A]
b) [Option B]
c) [Option C]
d) [Option D]

<details>
<summary>Answer</summary>

[Correct letter] -- [One-sentence explanation]

</details>
```

### Open-Ended

```markdown
**Q2 (Open-ended):** [Question text]

> Suggested answer points:
> - [Point 1]
> - [Point 2]
> - [Point 3]
```

### Coding Exercise

````markdown
**Q3 (Coding):** [Question text]

```[language]
# Starter code or problem scaffold (if applicable)
```

> Expected output or acceptance criteria:
> [Description]
````

---

## Difficulty Mix

| Slot | Type | Level |
|------|------|-------|
| Q1 | Any | Easy -- recall or comprehension |
| Q2 | Any | Medium -- application |
| Q3 | Any | Hard -- analysis or design |
| Q4 (optional) | Any | Any |

---

## Anchoring Rule

Every question must be answerable using only the content in that week's notes file. Do not reference topics from other weeks or prerequisites outside the notes.
