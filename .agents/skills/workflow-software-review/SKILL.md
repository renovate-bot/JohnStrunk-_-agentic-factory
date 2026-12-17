---
name: workflow-software-review
description: Use this workflow to review a change, local diff, or pull request (PR), or to run a fresh-eyes review. The workflow-software-development skill uses this workflow.
---

# Software Review

Use this workflow to review code, configuration, and documentation changes.
Run each pass in order on the same head revision.

## 1. Purpose and entry modes

This workflow supports two entry modes:

- **Local diff mode:** Runs before a PR exists. The
  `workflow-software-development` skill calls this mode.
- **PR mode:** Runs on an open PR. The calling skill or user supplies the
  fetched PR inputs.

Both modes run identical passes. Only the inputs and the output target differ.
Set the session title emoji to 🔍 while the review runs.

## 2. Preconditions

Before review, and after every fix round, complete these steps:

1. Synchronize with the current base branch.
2. Resolve generated and budget files in the direction of the base branch.
3. Refresh any tool cache that the synchronization changed.
4. Rerun the full local gate.
5. Record the head revision.
6. Confirm that no review automation is pending on the head revision. If any
   reviewer, human or automated, has not finished, or has reported an
   unresolved blocking finding (a **critical** or **major** finding, or a
   blocking review state), stop and report instead of proceeding. A pending
   reviewer is not a passing reviewer.

Review only that head revision. Discard findings on older revisions.

## 3. Reference material and sources of truth

Grade the change against three sources of truth:

- **(a) Phase 1 authoritative decisions:** The requirement source, accepted
  design decisions, explicit scope limits, and non-negotiable formats or
  interfaces.
- **(b) Declared repository contracts:** The support matrix, compatibility
  policy, and security or compliance policy.
- **(c) External requirement:** The linked issue, product requirements
  document (PRD), or PR description.

Every reviewer pass must name the source it graded against. A fresh-eyes
finding that contradicts a recorded decision escalates under Section 6. A
decision-aware pass applies the rejection rule in Section 6. Do not reject a
finding silently.

In PR mode, the decision set that the calling skill derives from the PR
description and the linked issue replaces source (a).

Read the full diff. Then read every file that the diff cites or depends on. For
design documents, read the sibling documents end to end. Contradictions live in
the parts that nobody cites. Check every claim against its source, and every
link against its target.

## 4. Passes, in order

Run each pass in order on the same head revision.

### Pass 0: Local CodeRabbit review (`general`)

- **Owner:** `general`
- **Ground owned:** Automated branch-diff review findings from CodeRabbit.

Run `coderabbit review --agent` on the branch diff. Address each finding, or
record why it does not apply. If the `coderabbit` command is missing or not
authenticated, skip this pass and record the skip in the review record. If no
local checkout of the head SHA exists, skip this pass and record the skip in the
review record. Do not install `coderabbit` silently.

### Pass 1: Fresh-eyes red-team review (`test-engineer`)

- **Owner:** `test-engineer`
- **Ground owned:** Premise validity, requirement mismatch, general correctness
  defects, and whether the tests prove the claimed behavior. Testing the mock,
  the wrong implementation, or the wrong behavior is a fail.
- **Does not own:** Style, complexity, duplication, naming, conventions,
  compatibility matrix, security control lists, and document wording. Later
  passes own those areas.

Do not give this reviewer the Phase 1 recorded decisions, the PR-mode decision
set, or the implementation rationale. Give it the requirement source only.
Instruct it to challenge the premises, the spec-versus-reality gap,
the documentation claims about behavior, and the test evidence. Name the
external requirement source it graded against.

Do not spawn the retired acceptance, code, compatibility, or security
reviewers. Report findings under **Critical**, **Major**, and **Minor**, with
`file:line` evidence.

### Pass 2: Acceptance criteria and scope (`test-engineer`)

- **Owner:** `test-engineer` (decision-aware)
- **Ground owned:** Acceptance criteria completeness, scope boundaries, and
  evidence mapping against authoritative decisions.

Run this pass with the following instructions and rubric:

- Use the Phase 1 authoritative decisions as the source of truth. Identify the
  source requirements and distinguish explicit criteria from inferred
  expectations. Call out ambiguity instead of silently resolving it.
- Map each criterion to relevant implementation and tests; report whether it is
  satisfied, partial, missing, or unverified. If broader content search is
  needed, report that limitation to the primary agent.
- Grading rubric:
  - **Critical** - An essential core, safety, security, or data-integrity
    acceptance criterion is unmet, making the change unsafe or fundamentally
    unable to deliver the requested behavior.
  - **Major** - An explicit important criterion is unmet, or evidence/tests
    are insufficient to establish a consequential user-visible behavior or
    regression boundary.
  - **Minor** - A secondary criterion or low-risk edge case has a
    test/evidence gap that does not undermine the core behavior or
    acceptance decision.
- Provide a concise criterion-to-evidence checklist and findings under
  **Critical**, **Major**, and **Minor**, in that order. For each finding
  include the `file:line`, concrete evidence and impact/scenario, why it meets
  the severity rubric, and an actionable recommendation. Name important checks
  not run plus the exact follow-up needed.

Reconcile findings under Section 6.

### Pass 3: Compatibility and migration (`test-engineer`)

- **Owner:** `test-engineer`
- **Ground owned:** Public APIs, CLI behavior, configuration, schemas, data and
  wire formats, migrations, and repository compatibility contracts.

Run this pass with the following instructions and rubric:

- First establish the repository's declared support matrix and compatibility
  policy from its documentation, manifests, and tests. If they are missing,
  state the uncertainty rather than inventing supported versions.
- Inspect affected public APIs, CLI behavior, configuration, schemas, file and
  wire formats, persisted data, plugin or extension points, and runtime or
  dependency requirements, as relevant to the change.
- Check compatibility across relevant old and new versions, including changed
  defaults, required fields, parsing/serialization, error behavior, client and
  server version skew, and rolling upgrades.
- For data or configuration migrations, assess upgrade steps, mixed-version
  operation, data preservation, downgrade or rollback behavior, and whether
  tests and documentation cover the supported path.
- Report only compatibility issues supported by the repository's contracts or
  clearly stated assumptions. Leave security findings to Pass 4 (security)
  unless they directly change compatibility.
- Grading rubric:
  - **Critical** - A confirmed break of an explicitly supported contract
    causes irreversible data loss or makes upgrades, startup, or
    interoperability impossible for a substantial supported segment, with no
    safe workaround.
  - **Major** - A supported API, CLI, configuration, data format, extension
    point, runtime baseline, or migration path is broken or materially
    risky, causing significant but recoverable disruption or lacking a
    necessary migration/rollout path.
  - **Minor** - A low-risk documentation, deprecation, or compatibility-test
    gap remains within supported behavior. Do not report breaks affecting
    only unsupported consumers; if the support policy is unclear, state
    uncertainty instead of assigning a finding severity.
- Provide a concise criterion-to-evidence checklist and findings under
  **Critical**, **Major**, and **Minor**, in that order. For each finding
  include the `file:line`, concrete evidence and impact/scenario, why it meets
  the severity rubric, and an actionable recommendation. Name important checks
  not run plus the exact follow-up needed.

Reconcile findings under Section 6.

### Pass 3b: Runtime wiring (`test-engineer`)

- **Owner:** `test-engineer`
- **Ground owned:** Whether the artifact the change produces actually works
  when executed: referenced paths exist, variables expand to non-empty
  values, committed pins and digests recompute equal against the real tree,
  and ported artifacts match their declared source.
- **Does not own:** The static contract (Pass 3), the code's internal logic
  (Pass 1 and Pass 5), and security findings (Pass 4).

Run this pass when the change touches configuration, harness, deployment,
environment, hook, or CI artifacts, or any committed pin, digest, or hash.
Skip it and record the skip when the change is code-only with no such
artifacts. Run this pass with the following instructions and rubric:

- Enumerate every path the artifact references. Check that each path exists
  in the change, in the base, or is created by a step the change also adds.
  A reference to a non-existent path with no creating step is a finding.
- Enumerate every variable the artifact relies on. Check that each has a
  named source (workflow, script, default, or literal) and that the source
  produces a non-empty value. A variable with no named source, or a source
  that expansion cannot resolve, is a finding.
- For every committed pin, digest, or hash, recompute the value from the real
  tree and compare it to the committed value. A committed value that does not
  recompute equal is a finding. Synthetic fixtures are not evidence for the
  committed artifact.
- For every artifact ported or copied from another artifact (a template, a
  base, a vendored file, a sibling configuration), diff the copy against its
  source. Every hunk not copied must be justified in the change. An
  unjustified omission is a finding.
- Execute the project's own verification path against the real committed
  inputs in enforce or fail-closed mode. A pass that leaves an unusable
  artifact undetected is a finding about the gate, not only about the
  artifact.
- Grading rubric:
  - **Critical** - The artifact cannot start or cannot complete its primary
    function as committed, and no element of the change creates the missing
    path, value, or pin.
  - **Major** - A supported path, variable, or pin is broken, missing, or
    unverified against the real tree such that failure appears only at
    execution time, or the port diverges from its source without
    justification.
  - **Minor** - A documentation, comment, or parity gap that does not prevent
    the artifact from working.
- Provide a concise criterion-to-evidence checklist and findings under
  **Critical**, **Major**, and **Minor**, in that order. For each finding
  include the `file:line`, concrete evidence and impact/scenario, why it meets
  the severity rubric, and an actionable recommendation. Name important checks
  not run plus the exact follow-up needed.

Reconcile findings under Section 6.

### Pass 4: Security (`test-engineer`)

- **Owner:** `test-engineer`
- **Ground owned:** Code and configuration security, supply chain and
  dependency integrity, and API and interface security.

Run this pass with the following instructions and rubric:

- Code & Configuration Security Inspection:
  - Audit all source code, environment templates, deployment scripts, and
    configuration files for common security flaws and insecure coding
    practices.
  - Enforce least privilege, defense-in-depth, proper input validation, and
    output sanitization across all system boundaries.
  - Guard against credential leaks, hardcoded secrets, insecure defaults, and
    weak cryptographic configurations.
- Supply Chain & Dependency Auditing:
  - Verify that third-party packages, libraries, base images, and external
    dependencies are securely sourced, pinned, and free from known
    vulnerabilities (CVEs).
  - Ensure software integrity checks (hashes, lockfiles, signature
    verification) are enforced during build and regeneration.
- API & Interface Security:
  - Review public, internal, and inter-service interfaces for authorization,
    authentication, rate limiting, and parameter validation.
- Grading rubric:
  - **Critical** - An immediately exploitable vulnerability is reachable on
    a realistic path; examples include authorization bypass, remote code
    execution, or significant sensitive-data exposure/corruption.
  - **Major** - A relevant OWASP-recommended security control is violated or
    missing, creating a plausible security weakness or materially increased
    risk even though immediate exploitability is not established.
  - **Minor** - A belt-and-suspenders hardening or defense-in-depth
    improvement would reduce residual risk, but no material exploitable path
    is supported by the evidence.
- Provide a concise criterion-to-evidence checklist and findings under
  **Critical**, **Major**, and **Minor**, in that order. For each finding
  include the `file:line`, concrete evidence and impact/scenario, why it meets
  the severity rubric, and an actionable recommendation. Name important checks
  not run plus the exact follow-up needed.

Reconcile findings under Section 6.

### Pass 5: Code quality and structure (`test-engineer`)

- **Owner:** `test-engineer`
- **Ground owned:** Architecture, complexity, duplication, naming,
  readability, error handling, repository conventions, algorithmic efficiency,
  memory growth, testability, and test design.

Pass 1 (fresh-eyes) owns general correctness defects, so do not duplicate those
findings in this pass. If Pass 1 did not report a correctness defect, report it
here. Do not suppress a finding by subject matter. Run this pass with the
following instructions and rubric:

- System architecture: Abstractions without at least two independent
  implementations is just obfuscation. YAGNI: Extra complexity => fail.
- Modularity, maintainability, and technical debt: Evaluate the cyclomatic
  complexity of new or changed functions. Anything over 10 => fail.
- Minimizing code duplication and complexity: Keep the code DRY. Copy-paste
  => fail.
- Readability and technical clarity: People need to be able to read and
  understand the code. Obfuscation, unclear naming, or poor documentation =>
  fail.
- Testability and test coverage: Can't be tested, can't be trusted => fail.
- Error handling and logging: Swallowing errors or failing silently => fail.
- Repository structure, organization, and conventions. Be neat, strive to fit
  in.
- Algorithmic efficiency: Computation isn't free. O(n^2) or worse (for large
  inputs) => fail.
- Memory usage and leaks: Memory isn't free. Unbounded growth or leaks => fail.
- Check that tests assert user-visible behavior rather than merely mirroring
  implementation details. Look for relevant boundary, failure, and regression
  cases, including whether a regression test would catch the original behavior
  based on the code and test evidence available to you.
- Grading rubric:
  - **Critical** - A high-confidence change-induced defect breaks a central
    supported workflow with severe impact, such as a broad outage or
    irreversible data loss/corruption.
  - **Major** - A confirmed correctness defect or substantial reliability,
    performance, or resource regression affects a supported path and
    materially impacts users or operations.
  - **Minor** - A localized low-impact edge case or actionable
    maintainability, readability, testability, or performance improvement
    that does not block release.
- Provide a concise criterion-to-evidence checklist and findings under
  **Critical**, **Major**, and **Minor**, in that order. For each finding
  include the `file:line`, concrete evidence and impact/scenario, why it meets
  the severity rubric, and an actionable recommendation. Name important checks
  not run plus the exact follow-up needed.

Reconcile findings under Section 6.

### Pass 6: Documentation truth (`editor`)

- **Owner:** `editor`
- **Ground owned:** Factual accuracy of changed documentation claims.

Run this pass only when the change touches documents. Skip this pass when
Phase 4 of `workflow-software-development` already fact-checked the documents on
this head revision. Pass 1 does not review document wording, so this pass is
the only owner of documentation accuracy among the review passes.

The `editor` subagent fact-checks each changed claim against code or
configuration evidence and returns exact replacement text. The `editor`
subagent does not edit files. Report findings with `file:line`, the claim,
contradicting evidence, and exact replacement text.

## 5. Finding identity and ownership

Assign every finding a stable ID `F<n>` and a `source` pass. Each finding has
one owner.

- If a later pass confirms an existing finding, cite its `F<n>` ID and do not
  restate the finding.
- If a later pass disagrees with an existing finding, state the disagreement and
  provide supporting evidence.

## 6. Reconciliation

Reconcile all findings after the passes complete:

- Record one disposition per finding: `fixed`, `rejected with rationale`, or
  `deferred`.
- A decision-aware pass that contradicts a recorded decision records the
  finding as `rejected with rationale`, not blocking, unless the finding
  supplies new evidence. Do not re-open a settled decision without new evidence
  and an explicit user request.
- **Escalation rule:** A fresh-eyes finding that contradicts a recorded decision
  is an **escalation**, not a rejection. Ask the user to confirm or amend the
  decision. If the decision changes, rerun the targeted passes against the
  amended decisions.
- Unresolved Critical and Major findings block approval. The caller owns the
  fix loop.
- Defer only Minor findings. Do not defer a Critical or Major finding.
- Record which pass found each finding.
- A blocking finding from any source, human or automated, blocks approval
  until it is fixed or rejected with rationale. The only exception is
  explicit, recorded user sign-off that names the finding being accepted.
  Silence from a reviewer is not a disposition; a passing gate is not a
  resolution of a blocking finding. If the gate is green and a blocking
  finding stands, the combination blocks.
- A deferred finding must link to the issue that tracks it. An untracked
  deferral is not a disposition.
- The review record must list every pending reviewer and every unresolved
  blocking finding at the time the review concludes. Do not report the head
  revision as reviewed while a reviewer has not finished on it.

In local diff mode, return unresolved findings to Phase 3 (Implement) of
`workflow-software-development`.

## 7. Output contract

Write the review record to a path that matches the entry mode:

- **Local diff mode:** Write the review record to `review-local.md` in the
  repository root. Do not commit it.
- **PR mode:** Write the review record to the path that the calling skill
  defines.

Include these items in the review record:

- Head SHA.
- Base ref and merge base.
- Decisions and contracts referenced.
- One criterion-to-evidence checklist per aspect pass.
- All findings with ID (`F<n>`), source pass, severity, `file:line`, evidence,
  and recommended action.
- Disposition for each finding (`fixed`, `rejected with rationale`, or
  `deferred`), including the tracking issue link for each `deferred` finding.
- A **Pending review automation** item naming every reviewer that had not
  finished on the head revision, or stating that none were pending, and every
  unresolved blocking finding with the recorded user sign-off, if any, for
  each one accepted.
- A separate **Fresh-eyes challenges** section that lists every escalated
  premise.
- A **What was checked** / **What was not checked** section.

Put a check that found nothing in **What was checked**. Never put a passing
check in a findings list.

## 8. Measuring overlap

Tag every finding with its source pass. After about ten reviews, measure three
things:

1. The share of Pass 1 findings that Pass 5 also reported (overlap).
2. The share of Pass 5 findings that Pass 1 missed (unique quality coverage).
3. The rate at which escalated premise challenges overturn a recorded decision.

If Pass 5 finds few unique defects and Pass 1 catches most of the defects that
Pass 5 reports, merge Pass 5 into Pass 1. If escalated challenges overturn decisions
often, add a premise check to Phase 1 of `workflow-software-development` instead
of adding reviewers.
