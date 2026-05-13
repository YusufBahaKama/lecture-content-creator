# Syllabus Format

How to structure `output/syllabus.md`.

---

## Parameters Header

The header stores all per-run parameters so downstream stages never re-ask.

```markdown
---
course_topic: {{COURSE_TOPIC}}
week_count: {{WEEK_COUNT}}
student_level: {{STUDENT_LEVEL}}
example_language: {{EXAMPLE_LANGUAGE}}
course_language: {{COURSE_LANGUAGE}}
notation_style: {{NOTATION_STYLE}}
---
```

Omit `notation_style` line if the user did not provide one.

---

## Week-by-Week Breakdown

One entry per week. Include a title and a scope note (2-3 sentences) describing what the lecture covers and what students should understand by the end.

```markdown
## Week 1: [Title]

[Scope: what topics are covered and what students should understand by the end.]

## Week 2: [Title]

[Scope: ...]
```

---

{{?TEXTBOOK_REFERENCES}}

## Textbook References

{{TEXTBOOK_REFERENCES}}

{{/TEXTBOOK_REFERENCES}}

{{?EXISTING_SYLLABUS}}

## Source Syllabus

The week-by-week breakdown above was adapted from:

{{EXISTING_SYLLABUS}}

{{/EXISTING_SYLLABUS}}
