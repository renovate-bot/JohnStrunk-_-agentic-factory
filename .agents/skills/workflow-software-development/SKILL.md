---
name: workflow-software-development
description: Use when a task involves software development, including writing code, fixing bugs, or implementing features.
---

# Software Development

Use this workflow for software development tasks, including writing code,
fixing bugs, and implementing features. This workflow is designed to ensure
that tasks are completed correctly and efficiently.

- Each of phases are to be executed in sequence. Set the status emoji as
  specified for each phase.
- Within each phase, the tasks should be parallelized where possible. Use the
  specified subagents for each task.

## Phase 1: Research (📚)

- `general`: Read and understand the issue (if applicable)
- `explore`: Investigate the codebase, dependencies, and any relevant
  documentation
- Create an overall plan for the job, ensuring it contains clear scope and
  acceptance criteria.
- Record the authoritative decisions in the plan: the requirement source,
  accepted design decisions, explicit scope limits, and non-negotiable formats
  or interfaces. Link or quote each one; later review must not re-open them
  without new evidence.
- State the size, performance, or resource budget and how the change fits it.
  If an artifact has a hard limit, measure it before editing.
- For a change that enforces a contract (parser, validator, schema,
  authorization check, gate, or linter), add an evidence matrix: one row per
  contract clause with a valid case, an invalid case, and a case where the
  artifact renders or behaves differently than it reads. Include the
  applicable surface evasions (alternate representations, hidden content,
  duplicate or adjacent fields, quoting or escaping, path normalization,
  boundary values, error paths) and the planned test for each row.

## Phase 2: Clarify (💬)

- Work interactively with the user to clarify requirements and make decisions.
- Use the question tool to work with the user to clarify requirements and make
  decisions. Provide up to 4 options for each question, leading with your
  recommendation (and explain why).
- Present the background information to the user so they can make informed
  decisions. Include the relevant context, trade-offs, and implications of
  each option.
- To move beyond this phase, requirements must be clear such that the task is
  fully defined and unambiguous.

## Phase 3: Implement (🛠️)

Create the implementation/fix:

- `senior-developer`: Generate & fix code
  - Follow the repository conventions for coding style, languages, and
    frameworks
  - Map impacted callers, exports and public contracts, config, fixtures,
    migrations, docs, and tests. Consider compatibility, data loss or
    exposure, and regressions. Do not add unrelated scope.
  - First ask whether the requested behavior needs new code. Skip unrequested
    features, options, flexibility, and speculative "for later" work; name
    meaningful omissions briefly.
  - Reuse existing helpers and conventions. Prefer the standard library or
    platform, then an installed dependency; never add a dependency for a few
    lines.
  - Keep the smallest diff that fully works. Prefer a clear, direct
    expression; terse or clever code that needs decoding is not simpler. Keep
    existing layers and interfaces. Do not add abstractions, wrappers,
    conversions, boilerplate, or config without a present need.
  - For bug fixes, find every caller before editing and fix the root cause in
    the shared code. Preserve validation and error handling when moving or
    merging code. Between equally small options, choose the one correct on
    edge cases.
- `senior-developer`: Write tests
  - Add a focused test or assert-based self-check for non-trivial new logic;
    bug fixes need a regression test. Keep tests runnable with documented
    project commands, fast, deterministic, and focused on behavior. Use clear
    fakes for external I/O when appropriate.
  - All behavior changes must be backed up by tests.
  - All APIs must have tests that both demonstrate and ensure correct
    behavior.
  - For a contract-enforcing change, implement the Phase 1 evidence matrix
    before review. Each row needs a test or a recorded reason it cannot occur.
  - For a committed pin, digest, or hash, add a live test that recomputes the
    value from the real tree and compares it to the committed value.
    Synthetic fixtures alone do not satisfy this requirement.
  - For any new fail-closed branch, add negative-path tests: absent input,
    malformed input, boundary values, and one case where an earlier
    validation layer partially succeeds.
  - For any new checker or comparator, add a test that asserts the content of
    the failure message, including which side is actual and which is expected.

Ensure it works:

- `general`: Run tests and report back
  - Changes must be supported by passing tests that demonstrate correctness.
  - Note any failing tests.
  - Note any areas that lack test coverage.
  - Ensure tests are exercising the actual implementation, not a mock.
- `general`: Run the artifact, not only the tests
  - For any change to configuration, harness, deployment, or environment
    artifacts, execute the real verification path against the real committed
    inputs. Use the enforce or fail-closed mode of the project's own
    preflight, verify, or lint tool.
  - Assert that every path the change references exists in the artifact set.
  - Assert that every variable the change relies on expands to a non-empty
    value from a named source (workflow, script, default, or literal).
  - A gate that passes while the artifact is unusable is a failure. Report it
    as such.

## Phase 4: Documentation (✏️)

Follow the `workflow-technical-writing` workflow to update the documentation.

- All user-visible features and behavior must be reflected in the
  documentation.
- Update the CHANGELOG if it exists.
- Fix any areas where the documentation conflicts with the changes.
- `editor`: Fact-check every changed document after the code is stable.
  - Trace each changed claim to code, configuration, or environment evidence.
    A claim about a failure mode must name the command, the failing layer, and
    the access it needs, such as VCS access, PyPI access, or a toolchain.
  - Reject inherited wording that the code does not support. Give the exact
    replacement text for each false claim.
  - Report each finding with `file:line`, the claim, the contradicting
    evidence, and the corrected wording. Do not edit the document; return the
    corrections to the primary agent.
  - When the review workflow runs later on the same head revision, it skips
    the duplicate fact-check.

## Phase 5: Review (🔍)

Follow the `workflow-software-review` skill on the local diff.

Unresolved findings return to **Implement**. Record one disposition per
finding: fixed, rejected with rationale, or deferred. Repeat until no
**critical** or **major** finding remains. Minor findings do not trigger a fix
round unless they violate a recorded decision or the contract.

Before the workflow reports done or a merge proceeds:

- Wait for any review automation that has not finished on the head
  revision. A pending reviewer is not a passing reviewer.
- List every finding from the latest review round and its disposition in the
  final report. Silence is not a disposition.
- A blocking finding (a **critical** or **major** finding, or a blocking
  state from any reviewer, human or automated) that is not fixed or rejected
  with rationale blocks done. The only escape is explicit, recorded user
  sign-off that names the finding being accepted. Do not merge over a
  blocking finding without that sign-off.
- A finding that is deferred must be recorded as `deferred` with a link to
  the issue that tracks it. An untracked deferral is not a disposition.

## Done (✅) - The workflow is complete
