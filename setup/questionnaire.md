# Onboarding Questionnaire: Ders Notu Uretici

<!-- Agent instructions: Read this file when the user types "setup". Ask the question
     below in a single conversational message. Collect the answer. Replace the placeholder
     across the specified file. After replacement, verify no {{PLACEHOLDER}} patterns
     remain in the workspace. -->

<!-- Design note: All other parameters (course topic, week count, student level, example
     language, notation style, existing syllabus, textbook references) are per-run and
     collected conversationally by Stage 01 at the start of each pipeline run.
     Only the default course language is a system-level setting worth configuring once. -->

---

### Q1: What language should lecture notes be written in by default?

This sets the default language for all generated notes and questions. It can be overridden at the start of any individual run.

- Placeholder: `{{COURSE_LANGUAGE}}`
- Files: `stages/01-intake/references/intake-questions.md`
- Type: free text
- Default: English

---

## After Onboarding

Tell the user: "Done. Your default note language is set to {{COURSE_LANGUAGE}}. When you are ready to generate notes for a course, go to `stages/01-intake/CONTEXT.md` -- it will ask you for the course-specific details."

After replacement, scan the entire workspace for remaining `{{` patterns (excluding those inside fenced code blocks and inline code spans). If any remain, ask for the missing information.
