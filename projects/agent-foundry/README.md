# Agent Foundry

**Status: Architecture exploration** · [Repository](https://github.com/zakkeasterbrook/agent-foundry) · Shell and documentation · Evidence: public repo

An agent-first project studio concept: a repository organizing specialized autonomous agents, mission definitions and reusable packages, with emphasis on constraint graphs and kill switches for autonomy. Treat it as design and scaffolding, not a production system. It informs the author's multi-agent practice: shared task queues, unique task identifiers, ownership to prevent duplicate work, and human review.

```mermaid
flowchart LR
  T[Shared task queue] --> A1[Agent: research]
  T --> A2[Agent: build]
  T --> A3[Agent: publish]
  A1 --> H[Human review]
  A2 --> H
  A3 --> H
  H --> T
```
