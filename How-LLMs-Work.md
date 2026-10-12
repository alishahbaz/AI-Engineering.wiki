# How LLMs Work: What Engineers Should Understand

[← Previous](Context-and-Loop-Engineering) · [Next →](Skills-Automations-and-Sub-Agents)

## Why this matters

The speaker warns that a language model's **time estimates** may not predict how quickly a tool-equipped agent can build a rough demo. For example, the transcript contrasts an estimate of weeks or months for a game with an agent creating a prototype in minutes. This is an illustration, not a reliable delivery forecast.

## Two inference concepts

**Model weights** are learned parameters used to generate predictions. At inference time, they may be loaded across GPU memory.

**KV cache** stores intermediate attention keys and values from processed tokens, allowing generation to reuse previous computation rather than recompute it each step.

```mermaid
flowchart LR
    A[Prompt and current tokens] --> B[Model inference]
    W[Loaded model weights] --> B
    K[KV cache: reusable attention states] <--> B
    B --> O[Next tokens]
```

## Practical implications

| Concept | Why it matters |
|---|---|
| Context window | Relevant information must fit within model limits |
| Tool use | Agent capability depends on access and permitted actions |
| Generated answers | Plausible output can still be wrong |
| Token-by-token generation | Model behavior is not the same as human memory or planning |

> The transcript mentions GPU memory and the KV cache briefly; this page adds simple explanations for clarity.

**Next:** [[Skills, Automations and Sub-Agents|Skills-Automations-and-Sub-Agents]]
