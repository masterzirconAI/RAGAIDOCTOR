# Anomaly catalog

This catalog distinguishes implemented checks from future work.

## Implemented in the foundation

| Code | Layer | Meaning | Evidence |
|---|---|---|---|
| RET-001 | Retrieval | No passages retrieved | Empty retrieved_chunks |
| RET-002 | Retrieval | All available retrieval scores are below configured threshold | Scores are present and all below threshold |
| RET-003 | Retrieval | Duplicate passages are present | Duplicate normalized passage content |
| GEN-001 | Generation | Generated answer is empty | Blank answer |

## Planned

| Code | Layer | Candidate detection method |
|---|---|---|
| ING-001 | Ingestion | Parser warnings, extraction completeness checks |
| CHK-001 | Chunking | Boundary and semantic-coherence evaluation |
| RET-004 | Retrieval | Query relevance and context coverage benchmark |
| RER-001 | Ranking | Pairwise relevance labels and NDCG/MRR |
| CTX-001 | Context | Lost parent/section context |
| GEN-002 | Grounding | Claim-to-evidence verification |
| GEN-003 | Citations | Citation/source mismatch |
| KNO-001 | Knowledge | Contradictory claims across sources |
| TMP-001 | Temporal | Stale or superseded source |
| SEC-001 | Security | Authorization boundary violations |
| OPS-001 | Operations | Latency/cost regression |

## Severity guidelines

- **critical:** security boundary or severe correctness risk.
- **high:** likely material impact on answer quality.
- **medium:** measurable quality or operational degradation.
- **low:** advisory optimization.

Severity must be evidence-based and configurable. A detector must abstain when required evidence is absent.
