---
name: vector-search
description: Configures vector search: metrics, HNSW/IVF, filters, hybrid. Use for pgvector/Qdrant/Elasticsearch vector features.
---

# Vector Search

## Instructions
1. Confirm embedding dimension and distance metric compatibility.
2. Choose exact vs ANN; tune HNSW/IVF for recall/latency.
3. Apply metadata filters (tenant/ACL) in the query.
4. Consider hybrid (BM25 + vector) and reranking.
5. Plan reindex on embedding model change.

## Constraints
- Benchmark before declaring a winner between pgvector and Qdrant.

## Verification
- Filter correctness
- Rough recall/latency expectations stated

## Expected output
Index config → query pattern → ops notes.
