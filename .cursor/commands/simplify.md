# /simplify

Identify unnecessary complexity in the current design or diff.

1. List abstractions/files that are not earning their keep.
2. Propose a simpler equivalent that still meets acceptance criteria.
3. Prefer deleting/inlining over adding indirection.
4. Do not simplify by removing required safety or tests.
