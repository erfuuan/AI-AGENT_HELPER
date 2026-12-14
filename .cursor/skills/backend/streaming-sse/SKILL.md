---
name: streaming-sse
description: Implements SSE/streaming responses with backpressure and cancellation. Use for LLM streams, progress events, or live feeds.
---

# Streaming & SSE

## Instructions
1. Choose SSE vs WebSocket vs chunked HTTP based on needs.
2. Define event schema; heartbeat/keepalive.
3. Propagate `AbortSignal` / client disconnect to cancel work.
4. Apply backpressure; bound buffers.
5. Auth on the stream endpoint.

## Constraints
- Do not buffer unbounded model output in memory.

## Verification
- Client disconnect cancels upstream work
- Events are well-formed

## Expected output
Endpoint design + event types + cancellation notes.
