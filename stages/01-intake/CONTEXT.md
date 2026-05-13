# Stage 01: Intake & Syllabus Planning

Collect course parameters and produce an approved week-by-week syllabus.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User | (conversation) | Full intake answers | All per-run parameters before content is generated |
| Reference | `references/intake-questions.md` | Full file | Questions to ask and variables to populate |
| Reference | `references/syllabus-format.md` | Full file | How to structure the output syllabus |
| Reference | `references/cross-validation.md` | Full file | How to fact-check topics and references against internet sources |

## Process

1. Ask all intake questions in one pass (topic, week count, student level, example language, course language, notation preference, existing syllabus, textbook references)
2. If user provides an existing syllabus, adapt and validate it; otherwise research the topic and propose a week-by-week breakdown
3. **Cross-validate the draft syllabus against internet sources** (see `references/cross-validation.md`):
   - Verify each week's topic name is canonical and accurately scoped for the field
   - Confirm the topic ordering reflects standard curricula for this subject
   - If textbook references were provided, verify they exist and match the stated course scope
   - Check that the overall depth and sequencing suits the stated student level (compare with real course pages or syllabi found online)
   - For any discrepancy found: note the issue and the corrected/alternative phrasing before presenting to the user
4. Present the cross-validated draft syllabus to user for approval or editing; surface any flagged discrepancies with your recommended resolution
5. Write approved syllabus with per-run parameters in header to output

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Cross-validated week-by-week syllabus with titles, scope notes, and any flagged discrepancies | Confirm, edit, or restructure before Stage 02 begins |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Full coverage | Syllabus has one entry per week for the full week count (from intake answer) with title and scope note |
| Parameter header | output/syllabus.md header contains all required per-run fields |
| Scope quality | Each scope note states what students will understand by the end of the lecture |
| Cross-validation | Every week topic was searched online; any discrepancy was either resolved in the draft or surfaced to the user with a recommendation |
| Reference accuracy | All user-provided textbook references were verified to exist and match the course scope |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Approved syllabus | `output/syllabus.md` | Markdown: parameters header + week number, title, scope notes |
