---
name: review-pr
description: >-
  Fetch a pull request (PR), run the workflow-software-review workflow, and
  format the review output. Use when asked to "review a PR", "review PR #N", or
  "give me a review".
---

# Reviewing a Pull Request

When asked to review a PR, follow this process. Write the output to a local
review document by default. Post comments to GitHub only when asked.

## 1. Fetch

Fetch PR metadata with `gh pr view --json` without the `body` field. Fetch the
PR diff with `gh pr diff`. Record the head SHA, the base branch, and the merge
base. Refer every line number in the review to the head SHA.

## 2. Build the review input package

Derive the authoritative decisions from the PR description and the linked
issue. Record the requirement source, accepted design decisions, scope limits,
and non-negotiable formats or interfaces. Fetch the PR body separately if
needed for this step.

Assemble the review input package with these items:

- Authoritative decision set
- PR title, PR description, and linked issue
- Diff and changed files
- CI status
- Existing review comments (to avoid re-reporting)

Pass the authoritative decision set to `workflow-software-review` as source
(a). Pass the linked issue and PR description as source (c). Pass the diff,
changed files, CI status, and existing review comments as PR inputs, not as
requirement sources.

## 3. Invoke the review

Follow the `workflow-software-review` skill in PR mode. Spawn the pass owners
that `workflow-software-review` names. Do not spawn any additional review
subagents beyond the passes defined in that skill.

## 4. Review document and comment format

The review record is `review-<PR number>.md`. Structure the review record in
this order:

1. Header: PR link, head and base SHAs, author, review date, and files touched.
2. Verdict: approve or request changes, then the blocking comments as a list,
   one line each with ID and title. Then any `chore`, then `praise`, then any
   `thought`. Include nothing else in the verdict.
3. Comments, grouped in this order:
   - Blocking comments
   - Non-blocking issues and suggestions
   - Todos, nitpicks, and questions
   - Other files

   Keep file order inside each group.
4. What was checked, and what was not.

Put the `F<n>` ID from `workflow-software-review` in each comment heading, for
example `### B5 (F3) · Request tools missing`. The group letter and number order
the posting, and `F<n>` links the comment to the review record.

### Comment format

Each comment is a heading, a location, and a
[Conventional Comment](https://conventionalcomments.org):

```markdown
### B5 · Request tools missing

`docs/architecture/architecture.md:505-519`

**issue (non-blocking):** The tool inventory has no request tools.

The Drafting Table agent creates and refines backlog requests
(`docs/architecture/user-interaction-flow.md:842-866`). The table has only
"WMS query" and "WMS resolve".

**suggestion:** Add `WMS request create/refine/link`.
```

- **Heading:** an ID and a title. The ID (group letter + number) is for
  cross-reference only. The title is how a reader remembers the comment:
  3 to 7 words that name the problem, not the location and not the fix.
  Titles are unique inside one review.
- **Location:** `path:line` or `path:start-end` at the head SHA, on its own
  line. Separate several ranges with commas.
- **Subject line:** `**label (decoration):** subject`. The subject is one
  sentence that states the claim. This line and the discussion are what
  gets pasted into GitHub. The heading and the location are not.
- **Discussion:** evidence with `path:line` citations, two to five lines,
  then the fix. An `issue` is always paired with a `**suggestion:**` line.
- **Labels:** `issue` for a concrete defect, `suggestion` for an improvement
  with its reason, `todo` for a small required change, `question` for a
  concern you cannot settle, `nitpick` for a preference, `praise` for what
  is right, `chore` for a task that must happen before merge and has no
  line to anchor to (it blocks, like an `issue (blocking)`), `thought` and
  `note` for non-blocking context.
- **Decorations:** always decorate `issue` with `(blocking)` or
  `(non-blocking)`. `(blocking)` means the PR must not merge until the
  comment is resolved. A `suggestion` without a decoration is non-blocking.

## 5. Disposition to decoration mapping

Map findings from `workflow-software-review` to Conventional Comment labels and
decorations based on disposition:

- Map an unresolved **Critical** or **Major** finding to `issue (blocking)`.
- Omit a **fixed** finding from the posted review.
- Map a **rejected with rationale** finding to `issue (non-blocking)` or omit
  it.
- Map a **deferred Minor** finding to `todo`.

Do not defer a **Critical** or **Major** finding.

## 6. Output and posting

Write the review to `review-<PR number>.md` in the repository root by default.
Do not commit the file. Do not push the file.

Post to GitHub only when asked. When you post to GitHub, end each post with
`*(AI generated)*`.

## 7. Rules for the content

- Post only what the author can act on. A check that found nothing (the
  branch is behind `main`, the merge is clean, no stale wording is left)
  goes in the "What was checked" section of the local document, never in
  the posted review or its comments.
- Problem first, then evidence, then fix. Say what is wrong before why.
- Every fix must make the design or the code simpler or more complete. Drop
  a proposal that adds more than it removes.
- Cite sources, not memory. A claim about another file carries its
  `path:line`.
- Short sentences, one idea each. If a comment needs more than about ten
  lines, split it or cut it.
- Mark uncertainty. "As far as I know" is allowed. A guess presented as a
  fact is not.
