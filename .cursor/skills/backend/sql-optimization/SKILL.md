---
name: sql-optimization
description: Analyzes and improves SQL: explain plans, indexes, N+1 removal. Use when queries are slow or N+1 is suspected.
---

# SQL Optimization

## Instructions
1. Get the actual query and `EXPLAIN`/`EXPLAIN ANALYZE` when available.
2. Identify sequential scans, bad joins, and selective filters.
3. Fix with rewrite, covering index, or batching — measure again.
4. Eliminate N+1 at the ORM/query layer.

## Constraints
- Do not add indexes without a query justification.
- Prefer evidence over guesswork.

## Verification
- Before/after plan or latency notes
- Correctness preserved

## Expected output
Bottleneck → change → measured effect.
