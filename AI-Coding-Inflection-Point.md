# AI Coding Inflection Point

[← Previous](The-Big-Picture) · [Next →](Spec-Driven-Development)

## What changed?

Previously, AI was mainly a coding assistant: suggest lines, functions, or tests. The speaker says today's coding agents can interpret a codebase, implement a feature, execute tests, and sometimes prepare or merge changes within a defined workflow.

| Earlier: autocomplete | Agent-oriented workflow |
|---|---|
| Developer specifies individual functions | Human assigns a feature or ticket |
| Suggestions require extensive manual integration | Agent explores files and integrates edits |
| Human drives every iteration | Agent may run a test-and-retry loop |
| Success is 'code suggested' | Success is 'requirements verified' |

```mermaid
flowchart TD
    A[Feature request] --> B[Inspect repository]
    B --> C[Plan code changes]
    C --> D[Implement]
    D --> E[Run tests]
    E --> F{Meets the defined outcome?}
    F -- No --> C
    F -- Yes --> G[Submit for review]
```

## Example

**Request:** Add password-reset functionality.

**Agent tasks:** understand existing authentication, implement reset flow, add tests, and produce a reviewable change.

**Human tasks:** decide policies, approve threat controls and data handling, and review before release.

> This example is illustrative; it is not a feature demonstrated in the transcript.

**Next:** [[Spec-Driven Development]]