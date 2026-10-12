# AI-Native Software Engineering

> A practical guide to how AI coding agents are changing software development—from autocomplete to feature delivery, specification-driven workflows, context management, and security.

**Based on:** a 10-chapter video transcript (approximately 10 minutes). This wiki simplifies and organizes the speaker's ideas. Any operational checklists and sample workflows are **additional practical guidance**, not statements made by the speaker.

## Start here

1. [[The Big Picture]] — what is changing and what is not.
2. [[AI Coding Inflection Point]] — autocomplete versus autonomous agents.
3. [[Spec-Driven Development]] — replace ambiguous prompts with clear outcomes.
4. [[Developer as Conductor]] — human decisions, agent execution.
5. [[Context and Loop Engineering]] — give agents the right information and feedback.
6. [[How LLMs Work]] — limitations, GPU weights, and KV cache.
7. [[Skills, Automations and Sub-Agents|Skills-Automations-and-Sub-Agents]] — reusable workflows.
8. [[Agent Security]] — prompt injection and sandboxing.
9. [[Future of Software Engineering]] — changing skills and roles.
10. [[Implementation Playbook]] — an applied workflow and templates.
11. [[Glossary]] — concise definitions.

## The whole story in one diagram

```mermaid
flowchart TD
    A[Human defines the goal] --> B[Clear specification and success criteria]
    B --> C[AI coding agent]
    C --> D[Read relevant context and use tools]
    D --> E[Implement code and tests]
    E --> F{Checks pass?}
    F -- No --> G[Review failures and iterate]
    G --> D
    F -- Yes --> H[Human reviews risk and design]
    H --> I[Approve and release]
```

## Key takeaway

AI may reduce manual implementation effort, but **architecture, critical judgment, verification, and secure orchestration remain essential**.

**Next:** [[The Big Picture]] · [[Implementation Playbook]]