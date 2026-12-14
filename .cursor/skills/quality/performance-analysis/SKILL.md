---
name: performance-analysis
description: Profiles latency/throughput bottlenecks with evidence. Use when optimizing slow APIs, queries, or agent loops.
---

# Performance Analysis

## Instructions
1. Define the SLI (p95 latency, RPS, tokens/sec).
2. Measure before changing anything.
3. Locate bottleneck (CPU, IO, DB, lock, network, model).
4. Apply one change; measure again.
5. Stop when within budget or diminishing returns.

## Constraints
- No premature micro-optimization.

## Verification
- Before/after numbers

## Expected output
Bottleneck → change → metrics.
