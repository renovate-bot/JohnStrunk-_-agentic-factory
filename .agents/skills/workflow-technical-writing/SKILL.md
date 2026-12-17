---
name: workflow-technical-writing
description: Use this workflow to write and update technical documentation, including user guides, API references, and internal documentation.
---

# Technical Writing

Use this workflow to write and update technical documentation, including user
guides, API references, and internal documentation. This workflow is designed
to ensure that tasks are completed correctly and efficiently.

- Each of phases are to be executed in sequence. Set the status emoji as
  specified for each phase.
- Within each phase, the tasks should be parallelized where possible. Use the
  specified subagents for each task.

## Phase 1: Research (📚)

- `general`: Read and understand the issue (if applicable)
- `explore`: Investigate any existing documentation and background material
- Create an overall plan for the job, ensuring it contains clear scope and
  acceptance criteria

## Phase 2: Write (🖊️)

- `technical-writer`: Write and update the text
  - Ensure all documentation is self-consistent and clear
  - All writing must conform to `asd-ste100`

## Phase 3: Review (🧑‍🏫)

Review the documentation changes by evaluating the following aspects:

- `editor`: Check for factual accuracy
  - Verify the factual accuracy of the text by cross-referencing with
    authoritative sources, specifications, and standards.
  - Ensure the text is based on verifiable facts where certainty is stated.
    Anything unsupported must be clearly marked as unverified opinion.
  - Grading rubric:
    - **Critical** - A high-confidence that a factual error or inconsistency
      materially misleads the reader or contradicts authoritative sources,
      specifications, or standards.
    - **Major** - An ambiguous or low-confidence factual error.
    - **Minor** - A minor omission or inconsistency that could improve clarity
      or accuracy but does not materially mislead the reader.
  - Provide a concise criterion-to-evidence checklist and findings under
    **Critical**, **Major**, and **Minor**, in that order. For each finding
    include the `file:line`, concrete evidence and impact/scenario, why it
    meets the severity rubric, and an actionable recommendation. Name
    important checks not run plus the exact follow-up needed.
- `editor`: Check grammar and style
  - All writing must conform to `asd-ste100` with a strictness appropriate to
    the document type.
  - Check for grammatical errors, spelling mistakes, and style
    inconsistencies. If Strunk & White wouldn't approve, you don't either!
  - Ensure the documentation is clear, concise, and free of slang and jargon.
  - Avoid em-dashes and semicolons where possible.
  - Grading rubric:
    - **Critical** - Confusing or run-on sentences, incorrect punctuation, bad
      grammar, or spelling mistakes.
    - **Major** - Inconsistent style, tone, or formatting.
    - **Minor** - Suggestions for improving clarity, conciseness, or
      readability.
  - Provide a concise criterion-to-evidence checklist and findings under
    **Critical**, **Major**, and **Minor**, in that order. For each finding
    include the `file:line`, concrete evidence and impact/scenario, why it
    meets the severity rubric, and an actionable recommendation. Name
    important checks not run plus the exact follow-up needed.

Take the findings from the review process and return to the **Write** phase to
address them. Repeat the review process until there are no more **critical**
or **major** findings. Minor findings are non-blocking.

## Done(✅) - The workflow is complete
