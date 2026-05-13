# Cross-Validation Guide

How to fact-check the draft syllabus against internet sources before presenting it to the user.

---

## When to Run

After building the initial week-by-week breakdown (whether from scratch or adapted from a user-provided syllabus), before the checkpoint presentation.

---

## What to Check

### 1. Topic Name Accuracy

For each week title, search for the exact phrase plus the subject area (e.g., `"lexical analysis" compiler course`). Confirm:
- The term is the standard, widely-used name for this concept in the field
- The scope note matches what that topic actually covers
- If multiple names exist (e.g., "lexing" vs "tokenization"), note the most common one for the target audience

**Flag if:** the proposed title uses a non-standard term, conflates two distinct topics, or misrepresents what the concept covers.

### 2. Topic Ordering & Progression

Search for syllabi or course pages from universities teaching the same subject (e.g., `"operating systems" syllabus site:edu`). Compare:
- Does the week-by-week order match standard teaching progressions?
- Are prerequisite concepts introduced before the topics that depend on them?
- Are any foundational topics missing?

**Flag if:** the proposed sequence skips a standard prerequisite or places an advanced topic before its foundations.

### 3. Textbook Reference Verification

If the user provided textbook references, search for each one (title + author). Confirm:
- The book exists and is published
- The edition cited (if any) is real
- The book actually covers the stated course topic at the stated level

**Flag if:** a reference cannot be found, the author/title combination is incorrect, or the book's scope does not match the course.

### 4. Student-Level Calibration

Search for course pages teaching this subject at the stated student level (e.g., `"programming language principles" "undergraduate" syllabus`). Compare:
- Is the depth (breadth of topics per week, assumed prerequisites) consistent with what similar courses cover?
- Are any topics included that are typically reserved for graduate courses?
- Are any topics too elementary for the stated level?

**Flag if:** the proposed syllabus is significantly above or below the typical depth for this student level.

---

## How to Report Discrepancies

Do not silently discard the user's input. For each issue found, include a **Discrepancy Note** in the draft presented to the user:

```
⚠ Week 4 title "Syntax Parsing" — more commonly called "Syntactic Analysis" or "Parsing" in the field.
  Recommended: rename to "Week 4: Parsing (Syntactic Analysis)".
  Source: standard compiler course curricula (MIT 6.035, Stanford CS143).
```

If no issues are found, state: `Cross-validation: all topics verified — no discrepancies found.`

---

## Search Strategy

Use targeted queries. Prefer:
- `site:edu` for real university syllabi
- `"[exact topic name]" "[subject area]"` for terminology checks
- Author + title searches for textbook verification

Two to three searches per week is sufficient. Do not spend more than one search on a topic unless a discrepancy is suspected.
