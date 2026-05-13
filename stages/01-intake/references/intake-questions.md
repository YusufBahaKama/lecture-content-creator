# Intake Questions

Ask all questions in one conversational pass. The user can answer in a single message.

---

## Required

**Q1: What is the course topic?**
Populates: `{{COURSE_TOPIC}}`
Example: "Programming Language Principles", "Compilers", "Operating Systems"

**Q2: How many weeks is the course -- 13 or 14?**
Populates: `{{WEEK_COUNT}}`

**Q3: What is the student level?**
Populates: `{{STUDENT_LEVEL}}`
Example: "2nd year undergraduate", "3rd year undergraduate", "graduate"

**Q4: What programming language should be used in code examples?**
Populates: `{{EXAMPLE_LANGUAGE}}`
Example: "Python", "Java", "Haskell", "C", "OCaml"

---

## Optional

**Q5: What language should the lecture notes be written in?**
Populates: `{{COURSE_LANGUAGE}}`
Default: English if not specified

**Q6: Are there notation or style conventions to follow?**
Populates: `{{NOTATION_STYLE}}`
Skip if not applicable

**Q7: Do you have an existing syllabus or topic list?**
If yes: paste it or describe it -- adapt and validate it
If no: research the topic and propose a breakdown from scratch
Enables: `{{?EXISTING_SYLLABUS}}` block in syllabus.md

**Q8: Are there specific textbooks or references to follow?**
If yes: list them
Enables: `{{?TEXTBOOK_REFERENCES}}` block in syllabus.md

---

## After Collecting Answers

Write all per-run parameters to the YAML header of `output/syllabus.md` before building the week-by-week breakdown. Downstream stages read parameters from there and do not re-ask.
