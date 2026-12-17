---
name: code-adjacent-architecture
description: >-
  Consult, write, or review architecture principles, global constraints, and decision records
  near the code they govern. Use for design changes affected by these registers, documenting
  binding project-wide rules, and recording structural choices that are costly to reverse in
  extended MADR 4.0.0.
---

# Code-adjacent architecture

Keep three distinct architecture registers in the project repository.

| Register | What to record |
| --- | --- |
| Principles | Durable orientations that guide future choices and leave room for trade-offs. |
| Global constraints | Short, binding rules with references to the documentation or code that details, enforces, or expresses them. A rule can have its own record even when its originating decision was never recorded. |
| Decisions | One ADR per structural choice that is costly to reverse, with its context, considered options, and rationale. Estimate reversal cost from effects such as migration, public compatibility, or coordinated rework. |

Before proposing or reviewing an architecture change, find the project register indexes and
read the applicable active principles and constraints. Use constraints to rule out options and
principles to weigh the remaining choices. Read relevant decisions for their context. Raise a
conflict with an active constraint explicitly and resolve it in the owning register before
proceeding with a conflicting design.

- Read [principle and constraint registers](references/registers.md) to locate, add, or update
  those records. It defines the shared metadata, fixed headings, and templates.
- Read [principle quality criteria](references/principle-quality.md) only when changing or
  evaluating a principle or the set of principles. Skip this reference when applying existing
  principles to a design or decision.
- Read [MADR 4.0.0](references/madr.md) and [catalogue extensions](references/extensions.md) to
  record or review a decision. Keep existing ADRs as history. A newly accepted ADR may link from
  **Decision Outcome** to a global constraint established by the choice.
