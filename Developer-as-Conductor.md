# From Implementer to Conductor

[← Previous](Spec-Driven-Development) · [Next →](Context-and-Loop-Engineering)

## The shift

The speaker describes engineers becoming more like **conductors or captains**: they decide goals, architecture, trade-offs, and milestones while agents execute work.

```mermaid
flowchart TB
    H[Human engineering lead] --> A[Architecture and priorities]
    H --> B[Scope and acceptance decisions]
    A --> C[Implementation agent]
    B --> C
    C --> D[Code and test evidence]
    D --> E[Human review and release decision]
```

## Example of a responsibility split

| Human accountability | Suitable agent assistance |
|---|---|
| Choose architecture and long-term trade-offs | Compare options, draft diagrams |
| Define milestones and acceptance criteria | Break a specification into tasks |
| Determine security and compliance requirements | Implement and test required controls |
| Review correctness and operational impact | Run tests and summarize findings |
| Decide whether to release | Prepare release evidence |

**Important:** The speaker's thesis is about changing priorities, not replacing responsible human review.

## Ask before delegating

- Is the expected outcome measurable?
- Which design decisions must remain with a human?
- What evidence must the agent provide?
- What permissions does the agent actually need?

**Next:** [[Context and Loop Engineering]]
