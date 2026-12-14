---
name: llm-provider-integration
description: Integrates OpenAI/Anthropic/Gemini behind a provider abstraction with routing, budgets, and streaming. Use when adding or refactoring LLM clients.
---

# LLM Provider Integration

## Instructions
1. Define a narrow provider interface (chat/stream/embed as needed).
2. Keep business logic free of SDK-specific types.
3. Centralize API keys via env; never hardcode.
4. Add timeouts, bounded retries, and usage/cost logging hooks.
5. Support model routing (quality/latency/cost) at the edge.

## Constraints
- Validate docs/APIs with Context7 or official docs before coding.
- Do not invent model names or SDK methods.

## Verification
- Mock + one real provider path if keys exist
- Cancellation/timeout behavior defined

## Expected output
Interface + adapter sketch + config surface.
