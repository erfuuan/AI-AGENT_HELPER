# Interview Quick Reference

Review before a live session. Keep prompts short; paste only what you need.

## Prompt templates

### Repository analysis
Inspect this repo: stack, entrypoints, data stores, and how a request flows. List the 5 most relevant files for: <GOAL>. Do not edit yet.

### Implementation planning
Goal: <GOAL>. Constraints: <TIME/STACK>. Propose a minimal plan: files to touch, data model, API shape, risks, acceptance criteria. Wait for approval before editing.

### Feature implementation
Implement the approved plan for: <FEATURE>. Smallest working change. Match existing patterns. Show the diff summary and how to verify.

### Bug investigation
Bug: <SYMPTOM>. Reproduce, locate root cause, propose the smallest fix, add a regression test if practical. Do not speculative-refactor.

### Code review
Review the current git diff for correctness, concurrency, security, performance, and missing tests. Severity-ordered findings only.

### Security review
Threat-model the change: authn/authz, injection, secrets, multi-tenant isolation, prompt/tool injection. Concrete exploits or N/A.

### Test generation
Given acceptance criteria: <CRITERIA>, add focused tests (success, failure, edge, concurrency if relevant). Run them and report actual results.

### System design
Design: <SYSTEM> for <SCALE>. Cover API, data model, consistency, failure modes, scaling path. Prefer simple diagrams and explicit trade-offs. Interview-depth, not enterprise boilerplate.

### AI Agent implementation
Build/design an agent for: <TASK>. Clarify tools, schemas, authz, loop limits, state/checkpoints, idempotency, and completion criteria. Single-agent first.

### RAG implementation
Design/implement RAG for: <CORPUS>. Cover chunking, embeddings, store, hybrid retrieval, permissions, rerank, evaluation metrics, and refresh strategy.

## Live coding checklist

1. Clarify requirements and constraints
2. Inspect existing code
3. Choose simplest valid architecture
4. Define acceptance criteria
5. Implement incrementally
6. Review the diff
7. Run tests
8. Check edge cases
9. Explain trade-offs

## AI engineering checklist

- [ ] Provider separated from business logic
- [ ] Structured outputs validated
- [ ] Tool args schema-validated + authz independent of model
- [ ] Agent loop with iteration/tool budgets
- [ ] Context/token budget managed
- [ ] RAG retrieval permissions + eval hooks
- [ ] Streaming/SSE if UX needs it
- [ ] Secrets never in prompts
- [ ] Observability (latency, cost, errors)
- [ ] Evaluation plan (not vibes-only)

## Slash commands

`/interview` `/plan` `/implement` `/review` `/debug` `/test` `/explain` `/system-design` `/rag` `/agent` `/security` `/simplify`

## Skills

Type `/` and search skill names under interview / backend / ai / quality.
