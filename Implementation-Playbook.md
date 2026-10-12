# Implementation Playbook: Start Using Agents Safely

[← Previous](Future-of-Software-Engineering) · [Glossary →](Glossary)

> **Added practical framework.** This is a suggested way to apply the transcript's concepts; the speaker did not prescribe this exact process.

## Recommended end-to-end workflow

```mermaid
flowchart TD
    A[1. Define problem and owner] --> B[2. Write specification]
    B --> C[3. Decide boundaries and risks]
    C --> D[4. Prepare context and sandbox]
    D --> E[5. Delegate bounded tasks]
    E --> F[6. Run automated checks]
    F --> G{Acceptance criteria met?}
    G -- No --> E
    G -- Yes --> H[7. Independent review]
    H --> I{Approved?}
    I -- No --> B
    I -- Yes --> J[8. Controlled release and monitoring]
```

## Gate checklist

| Stage | Deliverable | Exit gate |
|---|---|---|
| Define | Goal, owner, scope | Stakeholder confirms need |
| Specify | Requirements and acceptance tests | No blocking ambiguity |
| Plan | Tasks, design, risks | Human approves impactful decisions |
| Execute | Pull request with tests | Agent runs in bounded permissions |
| Verify | CI and security evidence | Required checks pass |
| Approve | Reviewed change | Authorized reviewer signs off |
| Release | Deployment and rollback plan | Monitoring and recovery ready |

## Copyable issue template

```markdown
# Feature
## Problem
[Why is this needed?]
## Desired behavior
[Observable user outcomes]
## Out of scope
[Explicit exclusions]
## Security and privacy requirements
[Controls and constraints]
## Acceptance criteria
- [ ] [Testable condition 1]
- [ ] [Testable condition 2]
## Required evidence
- Tests and command results
- Security review findings
- Changed files and design decisions
## Escalation conditions
[When to stop and ask a human]
```

## Prompt for a coding agent

> Implement the approved specification in a sandboxed branch. First identify ambiguities and security-sensitive decisions. Do not infer or silently change policy. Work in small changes, run relevant tests, and report evidence. Do not access production secrets or deploy without explicit authorization.

## What success looks like

You can trace every generated change back to a requirement, an acceptance test, and a human approval decision.

**Related:** [[Spec-Driven Development]] · [[Context and Loop Engineering]] · [[Agent Security]]
