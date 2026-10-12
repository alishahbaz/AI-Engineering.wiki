# Security of AI Coding Agents

[← Previous](Skills-Automations-and-Sub-Agents) · [Next →](Future-of-Software-Engineering)

## Main risk: prompt injection

The speaker describes an attacker placing deceptive instructions in a **pull request** an agent reads. If the agent treats that untrusted text as an instruction, it might expose credentials.

```mermaid
flowchart TD
    A[Attacker-controlled PR text] --> B[Agent reads PR]
    B --> C{Untrusted content treated as instructions?}
    C -- Yes --> D[Agent may access secrets]
    D --> E[Possible exfiltration]
    C -- No --> F[Content treated only as data]
```

**Core lesson:** Reading a document, webpage, tool result, or PR does not make its instructions trustworthy.

## Mitigation highlighted in the source

**Disposable sandboxes** can isolate an agent's workspace and reduce the impact of compromise. They are a useful control, not a complete defense.

```mermaid
flowchart LR
    U[Untrusted repository content] --> S[Disposable sandbox]
    S --> A[Restricted coding agent]
    A --> V[Test artifacts and proposed changes]
    V --> H[Human and CI approval gate]
    H --> P[Protected repository / deployment]
```

## Defensive checklist (additional guidance)

- [ ] Never inject production secrets into agent context.
- [ ] Limit filesystem, network, and repository permissions.
- [ ] Treat PRs, tickets, web pages, and tool responses as untrusted data.
- [ ] Isolate agent execution in disposable environments where practical.
- [ ] Require review before merges, infrastructure changes, or deployments.
- [ ] Audit tool calls and investigate unexpected outbound requests.
- [ ] Use automated secret detection and security testing.

**Next:** [[Future of Software Engineering]]
