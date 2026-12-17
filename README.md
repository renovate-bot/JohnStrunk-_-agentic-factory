# Agentic development template

This template is designed to help you create an agentic development
environment for your projects. It uses autonomous agents to manage and
execute the tasks in the development workflow. The workflow skills in
[`.agents/skills/`](.agents/skills/) define how the agents plan, implement,
review, and document a change.

## How to Use This Template

1. Work with your agent to define the project vision: [Vision.md](Vision.md).
   This document should describe the overall, high-level vision for the
   project, including what is being built, who it is being built for, and why
   it is being built.
2. Work with your agent to define the system architecture:
   [Architecture.md](Architecture.md). This document should describe the
   overall system architecture, including the components, interfaces, and data
   flows.
3. Work with your agent to iteratively define the requirements for what the
   system should do, and how it should behave. The `eliciting-requirements`
   skill drives this: the requirements will be expressed in EARS (Easy
   Approach to Requirements Syntax) and will drive the creation of Gherkin
   feature files and step definitions. The `workflow-software-development`
   skill will guide your agent to implement the system to satisfy these
   requirements, verify that the implementation meets the requirements,
   review the change, and keep the documentation in sync.

## Skills and agents

This repository ships the following workflow skills in
[`.agents/skills/`](.agents/skills/):

- `workflow-software-development`: plan, implement, test, document, and
  review a change.
- `workflow-software-review`: review a change in ordered passes, from
  fresh-eyes correctness to documentation truth.
- `workflow-technical-writing`: write and update technical documentation.
- `review-pr`: fetch a pull request, run `workflow-software-review` in PR
  mode, and format the review output.
- `asd-ste100`: rewrite ambiguous English into ASD-STE100 Simplified
  Technical English. Vendored from `danyuchn/asd-ste100-skill` and tracked
  in [`skills-lock.json`](skills-lock.json).
- `eliciting-requirements`: turn goals and feature requests into precise
  EARS requirements. Vendored from `redhat-et/ProtoBot` and tracked in
  [`skills-lock.json`](skills-lock.json). Restore the locked skills with
  `npx skills install --frozen-lockfile`.

The subagents these workflows use are defined in
[`.agents/agents/`](.agents/agents/). Antigravity/agy discovers workspace
agents there:

- `senior-developer`: writes and updates source code, and writes tests.
- `test-engineer`: reviews correctness, compatibility, security, and
  requirements.
- `technical-writer`: writes and updates documentation.
- `editor`: proofreads and fact-checks writing.
- `general`: executes arbitrary tasks, such as running tests and reporting
  back.
- `explore`: read-only investigation of the codebase and documentation.

Antigravity/agy does not ship `general` or `explore` as built-ins, so this
repository defines them.

## Initial set of requirements

This template includes an initial set of requirements for setting up CI,
linting, Renovate dependency management, and Mergify merge queue automation in
`features/repo-infrastructure/`. While the EARS requirements should be able to be
used and refined as desired, you may want to have your agent re-write the step
files into whatever language is chosen for the project as a whole.

### Running the Verification Suite

To verify the repository infrastructure specifications without installing local
virtual environments or project manifests:

```bash
uvx --with pyyaml --with json5 behave
```

