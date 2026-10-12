# Skills, Automations and Sub-Agents

[← Previous](How-LLMs-Work) · [Next →](Agent-Security)

These mechanisms help create repeatable engineering workflows.

## Three building blocks

| Mechanism | Plain-language meaning | Example |
|---|---|---|
| Skill | Reusable instructions and project know-how, often in Markdown | Consistent API review checklist |
| Automation | A scheduled or event-triggered action | Run validation when a pull request opens |
| Sub-agent | A delegated agent handling a narrower task | Investigate a dependency or test a library |

```mermaid
flowchart TD
    H[Main engineering agent] --> S[Load relevant skill]
    H --> A[Trigger automation]
    H --> T[Delegate bounded investigation]
    T --> R[Findings and test evidence]
    R --> H
    S --> H
    A --> C[Checks and workflow result]
    C --> H
```

## How they fit together

An agent implementing a feature can apply a review **skill**, call a narrowly scoped **sub-agent** to evaluate a dependency, and have a CI **automation** validate the result.

## Guardrails (additional guidance)

Keep skill instructions versioned, limit delegation scopes, grant minimal tool permissions, and make every automated change traceable.

**Next:** [[Agent Security]]
