---
name: code-review
description: Reviews diffs for correctness, concurrency, security, and maintainability. Use when reviewing PRs or current git changes.
disable-model-invocation: true
---

# Code Review

## Instructions
1. Read the diff and related tests.
2. Prioritize: correctness → security → concurrency → performance → style.
3. Require evidence for risky claims.
4. Suggest minimal fixes; avoid rewrite-urges unless necessary.

## Severity
- Critical: must fix
- Major: should fix before merge
- Nit: optional

## Verification
- Findings reference files/lines
- No fabricated issues

## Expected output
Severity-ordered review notes.
