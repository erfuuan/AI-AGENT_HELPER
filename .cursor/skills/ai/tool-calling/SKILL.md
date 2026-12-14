---
name: tool-calling
description: Implements tool calling with JSON schemas, authz, and safe execution. Use when exposing tools/functions to an LLM.
---

# Tool Calling

## Instructions
1. Define tools with explicit JSON schemas and descriptions.
2. Validate arguments; reject unknown fields when appropriate.
3. Authorize independently of the model (user/tenant/scopes).
4. Return structured tool results; treat as untrusted in later prompts.
5. Bound parallel tool calls to independent operations.

## Constraints
- No unrestricted shell/file tools in interview demos without sandboxing.

## Verification
- Invalid args rejected
- Unauthorized calls blocked
- Schema examples provided

## Expected output
Tool specs + validation/authz flow.
