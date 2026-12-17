# AGENTS

## Development methodology

This repository is structured as a spec-driven workflow. All system
behavior, configuration, and code is defined via the specifications in
the `features` directory.

### Authoritative artifacts

The following artifacts are considered to be source-of-truth, defining the
specification of the system:

- [`/Vision.md`](Vision.md) - The high-level "vision" for the system/project,
  including its goals and objectives. Start here to understand the purpose of
  the system.
- [`/Architecture.md`](Architecture.md) - The architecture of the system,
  including its components and their interactions. This document provides a
  high-level overview of how the system is structured. It should not contain
  implementation details, only the high-level components and their interfaces
  to each other and the external world.
- [`/features/**`](features) - This directory contains the specifications for
  the system's features, written in Gherkin syntax, and the step definitions.
  See [`/features/AGENTS.md`](features/AGENTS.md) for the authoritative format,
  tagging requirements, and directory layout.
- [`/AGENTS.md`](AGENTS.md), [`/.agents/**`](.agents), and
  [`/.opencode/**`](.opencode) - These files contain the development
  methodology and the definitions of the agents that develop and test the
  system.

### Incremental development vs. Clean-room regeneration

- **Incremental development is the norm:** Implementation code,
  configurations, and test step definitions are checked into version control.
  Daily evolution proceeds incrementally, maintaining existing working
  features while adding or refining behavior.
- **Regeneration invariant:** All code and step implementations remain
  conceptually derived from the authoritative artifacts. It must always be
  possible to delete all derived artifacts and regenerate the system from
  scratch using only the authoritative artifacts.

### Language and framework selection

- **Consistency:** The programming language, framework, and toolchain must
  remain consistent within a given generation of the project.
- **Freedom of choice:** Unless an authoritative requirement in
  [`/Vision.md`](Vision.md), [`/Architecture.md`](Architecture.md), or
  [`/features/**`](features) explicitly mandates a specific technology, the
  agent is free to select the most suitable modern language and framework for
  that generation.

### Skills and agents

The development workflows are defined as skills in
[`.agents/skills/`](.agents/skills/):

- **[`workflow-software-development`](.agents/skills/workflow-software-development/SKILL.md)** —
  Use for any task that involves writing code, fixing bugs, or implementing
  features. Runs Research, Clarify, Implement, Documentation, and Review
  phases in sequence. The Documentation phase uses
  `workflow-technical-writing`. The Review phase uses `workflow-software-review`.
- **[`workflow-software-review`](.agents/skills/workflow-software-review/SKILL.md)** —
  Use to review a change, local diff, or pull request (PR), or to run a
  fresh-eyes review. Runs a fixed set of passes on the same head revision,
  in order.
- **[`workflow-technical-writing`](.agents/skills/workflow-technical-writing/SKILL.md)** —
  Use to write and update technical documentation, including user guides,
  API references, and internal documentation.
- **[`review-pr`](.agents/skills/review-pr/SKILL.md)** —
  Fetch a pull request, run `workflow-software-review` in PR mode, and
  format the review output. Use when asked to review a PR.
- **[`asd-ste100`](.agents/skills/asd-ste100/SKILL.md)** —
  Rewrite ambiguous English into ASD-STE100 Simplified Technical English.
  All English writing in this repository conforms to it.

The `eliciting-requirements` skill from `redhat-et/ProtoBot` is vendored in
[`.agents/skills/eliciting-requirements/`](.agents/skills/eliciting-requirements/)
and tracked in [`skills-lock.json`](skills-lock.json).

Specialized subagents are defined in [`.agents/agents/`](.agents/agents/) and
mirrored in [`.opencode/agents/`](.opencode/agents/) for compatibility with
both Antigravity and OpenCode v2. The workflow skills use these subagents:

1. **[`senior-developer`](.agents/agents/senior-developer.md)** —
   Implementation agent:
   - Writes and updates source code to satisfy the requested change.
   - Follows repository conventions and keeps the smallest complete diff.
   - Writes tests that back all behavior changes.
   - Used by `workflow-software-development` (Implement phase).

2. **[`test-engineer`](.agents/agents/test-engineer.md)** — Review and audit
   agent:
   - Reviews changes for correctness, compatibility, security, and
     requirements.
   - Reports findings but does not fix them.
   - Used by `workflow-software-review` (Passes 1 through 5).

3. **[`technical-writer`](.agents/agents/technical-writer.md)** —
   Documentation agent:
   - Writes and updates technical documentation.
   - Keeps the documentation self-consistent and clear.
   - Used by `workflow-technical-writing` (Write phase).

4. **[`editor`](.agents/agents/editor.md)** — Proofreading and fact-checking
   agent:
   - Checks changed documentation for factual accuracy, grammar, and style.
   - Does not edit files. Returns corrections to the calling agent.
   - Used by `workflow-software-development` (Documentation phase),
     `workflow-software-review` (Pass 6), and `workflow-technical-writing`
     (Review phase).

The workflow skills also use the built-in `general` and `explore` subagents.
The agent harness provides them. They are not defined in this repository.

### Development workflow

1. **Develop:** Use the `workflow-software-development` skill. Work through
   the Research, Clarify, Implement, Documentation, and Review phases in
   sequence.
2. **Capture requirements:** Express requirements as EARS rules and Gherkin
   feature files under `features/`, per
   [`features/AGENTS.md`](features/AGENTS.md). The `eliciting-requirements`
   skill supports this step.
3. **Implement behavior:** The `senior-developer` agent implements system
   code, configurations, and dependencies to make the failing scenarios pass.
4. **Document:** The `workflow-technical-writing` skill keeps the docs in
   sync with the change. The `editor` agent fact-checks the result.
5. **Review, audit, and gate:** The `workflow-software-review` skill reviews
   the local diff in ordered passes. Unresolved critical or major findings
   block completion. The `security` pass is part of that review.
