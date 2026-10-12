# Spec-Driven Development (SDD)

[← Previous](AI-Coding-Inflection-Point) · [Next →](Developer-as-Conductor)

## One-sentence definition

**Spec-driven development** means writing down requirements and observable outcomes, then giving that specification to an AI agent to implement and verify.

Instead of repeatedly asking for changes with ambiguous prompts, the human creates an explicit contract.

```mermaid
flowchart LR
    A[Business need] --> B[Specification]
    B --> C[Agent plan]
    C --> D[Implementation]
    D --> E[Automated verification]
    E --> F[Human acceptance]
```

## What makes a useful specification?

The following is **practical guidance added to the transcript**:

| Section | Question answered |
|---|---|
| Goal | What problem are we solving? |
| Scope | What is in and out? |
| Functional requirements | What must users be able to do? |
| Nonfunctional constraints | What reliability, privacy, performance and accessibility apply? |
| Interfaces and data | What APIs, data models and integrations are expected? |
| Acceptance criteria | How will we objectively know it works? |
| Testing | Which checks must run? |
| Open decisions | Which unknowns block implementation? |

## Example: small specification

```markdown
# Feature: Saved Shopping List
Goal: A signed-in user can save a list and reopen it later.
In scope: create, view, rename and delete personal lists.
Out of scope: sharing lists across users.
Security: users must not read or change other users' lists.
Acceptance criteria:
- Creating a list persists it for the signed-in user.
- A user cannot access another user's list by changing an ID.
- Automated tests cover success and authorization failures.
```

## Common failure

A large document is not automatically a good specification. **Ambiguity, contradictions, and untestable acceptance criteria** still produce agent drift.

**Next:** [[Developer as Conductor]]