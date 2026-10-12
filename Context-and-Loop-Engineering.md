# Context Engineering and Loop Engineering

[← Previous](Developer-as-Conductor) · [Next →](How-LLMs-Work)

These are **two different problems**.

## Context engineering: give the agent the right information

A coding model has a limited context window. Its input may include source code, instructions, documentation, external tool results, skills, and MCP-connected resources. Too much irrelevant information competes with what matters.

```mermaid
flowchart TD
    A[Task] --> B[Context selection]
    C[Relevant code] --> B
    D[Specification and decisions] --> B
    E[Tool and skill instructions] --> B
    B --> F[Agent's working context]
    F --> G[Implementation]
```

**Example:** For an authorization change, give the agent the relevant endpoints, policies, identity model, test fixtures, and expected behavior—not the entire unrelated project history.

## Loop engineering: let feedback drive iteration

The human defines the objective and stop conditions. The agent runs a repeated **implement → check → fix** sequence.

```mermaid
flowchart TD
    A[Goal plus stop conditions] --> B[Attempt implementation]
    B --> C[Execute checks]
    C --> D{All required checks pass?}
    D -- No --> E[Analyze failure]
    E --> B
    D -- Yes --> F[Return evidence for approval]
```

## Important safety boundary

An automated loop should have a finite attempt limit, clear permissions, and escalation rules. Passing tests does **not** by itself prove correctness or safety. These controls are added operational guidance.

**Next:** [[How LLMs Work]]
