---
name: git-diff-review
description: Reviews the current git working tree and diff for scope, risk, and completeness. Use before finishing a task or committing.
disable-model-invocation: true
---

# Git Diff Review

## Instructions
1. Run `git status` and `git diff` (and staged diff).
2. Summarize changed files by intent.
3. Flag unrelated changes, missing tests, and secret risk.
4. List verification commands still needed.

## Constraints
- Do not commit unless asked.

## Verification
- Summary matches the actual diff

## Expected output
File list → risks → verify checklist.
