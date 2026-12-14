---
name: rag-pipeline
description: Designs end-to-end RAG: ingest, chunk, embed, retrieve, generate, evaluate. Use for knowledge Q&A or document agents.
---

# RAG Pipeline

## Instructions
1. Separate ingest/index from query-time retrieval.
2. Choose chunking + metadata (source, tenant, ACL).
3. Embed with a versioned model; store vectors + payload.
4. Retrieve (hybrid if needed) → optional rerank → generate with citations.
5. Evaluate retrieval and answers separately.

## Constraints
- Enforce permissions at retrieval, not only in the prompt.
- Do not assume one vector DB is always best.

## Verification
- Stale/deleted docs excluded
- Citation/source metadata present
- Metrics defined (Recall@K, faithfulness, etc.)

## Expected output
Pipeline stages → store choice → eval plan.
