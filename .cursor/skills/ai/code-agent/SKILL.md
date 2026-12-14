---
name: code-agent
description: Builds code-generation agents that inspect repos, edit safely, and verify with builds/tests. Use for coding agents or app builders.
---

# Code Agent

## Instructions
1. Inspect repo structure and conventions before editing.
2. Plan file-level changes; apply incremental patches.
3. Validate dependencies against real docs.
4. Run typecheck/tests; feed errors back into the loop.
5. Isolate execution (sandbox); never trust model "done" claims.

## Constraints
- Preserve unrelated code.
- Bound iterations and shell permissions.

## Verification
- Build/tests actually run
- Diff reviewed for scope

## Expected output
Agent plan → tools → verify loop.
