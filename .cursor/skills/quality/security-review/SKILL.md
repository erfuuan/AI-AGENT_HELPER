---
name: security-review
description: Performs a focused security review: injection, authz, secrets, tenant isolation, prompt/tool injection. Use for security passes.
disable-model-invocation: true
---

# Security Review

## Instructions
1. Map trust boundaries and entry points.
2. Check authn/authz and cross-tenant access.
3. Check injection (SQL, command, path) and secret handling.
4. For AI features: tool authz, output validation, prompt injection surfaces.
5. List concrete exploits or mark N/A.

## Constraints
- Ask before any exploit attempt against non-local systems.

## Verification
- Each finding has impact + fix direction

## Expected output
Threat notes → findings → remediations.
