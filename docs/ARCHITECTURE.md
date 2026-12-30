# Architecture

## Mission

RAG AI Doctor is a reliability and controlled-remediation layer for existing Retrieval-Augmented Generation systems. It is not a replacement for a RAG framework, LLM provider or vector database.

## Logical architecture

```text
RAG frameworks / custom pipelines
              |
      Framework adapters
              |
       Trace normalization
              |
  +-----------+------------+
  |           |            |
Ingestion  Retrieval    Generation
analysis   analysis      analysis
  |           |            |
  +-----------+------------+
              |
       Finding registry
              |
      Root-cause hypotheses
              |
      Repair recommendations
              |
      Isolated evaluation runner
              |
     Quality / latency / cost gates
              |
         Human approval
              |
     Customer-controlled rollout
```

## Components

1. **Adapters:** translate framework/provider traces into the stable internal contract.
2. **Trace normalizer:** validates and bounds incoming diagnostic payloads.
3. **Analyzers:** deterministic, statistical or model-assisted checks. Each check declares the evidence it requires.
4. **Finding model:** stable code, layer, severity, explanation, evidence and recommended action.
5. **Root-cause engine:** ranks hypotheses and separates measured facts from uncertain explanations.
6. **Recommendation engine:** produces candidate changes, expected impact and risks.
7. **Evaluation runner:** replays a fixed dataset against baseline and candidate configurations.
8. **Approval gate:** prevents unreviewed changes from reaching production.

## Trace contract

A trace may contain:
- `trace_id`: unique trace identifier.
- `question`: user query; sensitive and optional in production.
- `retrieved_chunks`: ordered passages with chunk ID, source ID and optional score.
- `answer`: generated answer; sensitive and optional.
- `metadata`: non-secret provider, model, timing and pipeline metadata.

Never include credentials or confidential customer data in a public issue or demo. Redact or omit text where it is not required for diagnosis.

## Diagnostic semantics

A finding is an observation, not necessarily a root cause. A recommendation is a hypothesis, not proof of improvement. Every detector must document its evidence, assumptions, thresholds and known failure modes.

Missing scores must not be interpreted as low scores. Similarity scores from different embedding models or stores are not directly comparable without calibration.

## Repair lifecycle

1. Snapshot the baseline configuration and evaluation dataset.
2. Generate an isolated candidate configuration.
3. Replay the same cases with the same evaluation protocol.
4. Compare answer quality, retrieval quality, latency, cost and security guardrails.
5. Reject candidates that violate guardrails or regress critical cases.
6. Require explicit human approval for production rollout.
7. Retain the audit record and rollback configuration.

The initial release has no production write path.
