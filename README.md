# RAG AI Doctor

<p align="center">
  <strong>Diagnose. Repair. Validate. Optimize.</strong><br/>
  An open-source reliability and controlled self-repair layer for Retrieval-Augmented Generation systems.
</p>

<p align="center">
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/network/members"><img alt="GitHub forks" src="https://img.shields.io/github/forks/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/status-early%20development-orange?style=for-the-badge">
</p>

**RAG AI Doctor** aims to make RAG systems observable, diagnosable and safer to improve. It inspects retrieval and generation traces, detects evidence-backed anomalies, identifies likely root causes, recommends targeted changes, and evaluates candidate repairs against reproducible tests.

> **Project status: early development.** The current repository contains the initial architecture and diagnostic API foundation. Framework integrations, persistence, LLM-based diagnosis and repair execution are planned, not yet available. Contributions and feedback are welcome.

## Why this project?

RAG quality problems are often difficult to locate. A weak answer may originate in document parsing, chunking, embeddings, retrieval filters, ranking, context assembly, prompts, model behavior, or missing source data. Improving the LLM alone does not necessarily fix the cause.

RAG AI Doctor is designed to answer four questions:

1. **What failed?** Detect a measurable anomaly in a RAG trace.
2. **Why might it have failed?** Rank root-cause hypotheses and show supporting evidence.
3. **What should change?** Recommend a targeted repair with expected trade-offs.
4. **Did the change help?** Replay the same evaluation cases and compare quality, latency and cost.

## Planned capabilities

| Capability | Purpose | Status |
|---|---|---|
| Trace ingestion contract | Normalize RAG execution evidence | Foundation |
| Deterministic anomaly checks | Detect empty retrieval, low scores, duplicate passages and missing answers | Foundation |
| Diagnostic findings | Explain anomalies with evidence and recommendations | Foundation |
| Framework adapters | Connect existing RAG implementations | Planned |
| Root-cause intelligence | Rank plausible causes without inventing evidence | Planned |
| Repair experiments | Test candidate chunking/retrieval/prompt configurations in isolation | Planned |
| Evaluation and regression | Compare baseline and candidate results | Planned |
| Dashboard and project management | Explore traces, findings and experiments | Planned |

## Architecture

```text
 Existing RAG application
   LangChain / LlamaIndex / Haystack / custom
                  |
             Trace adapter
                  |
          Normalized trace model
                  |
          Diagnostic analyzers
                  |
          Findings + evidence
                  |
          Root-cause hypotheses
                  |
         Repair recommendations
                  |
       Isolated evaluation sandbox
                  |
       Baseline / candidate comparison
                  |
           Human approval
                  |
       Customer-controlled rollout
```

The product is intended to complement existing RAG frameworks, not replace them. See [Architecture](docs/ARCHITECTURE.md), [Anomaly catalog](docs/ANOMALY_CATALOG.md) and [Roadmap](docs/ROADMAP.md).

## Quick start

Requirements: Python 3.11 or newer.

```bash
git clone https://github.com/masterzirconAI/RAGAIDOCTOR.git
cd RAGAIDOCTOR

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

pip install -e ".[dev]"
uvicorn rag_doctor.api.main:app --reload
```

Then open:
- API health: http://127.0.0.1:8000/health
- Interactive API documentation: http://127.0.0.1:8000/docs

Run tests and lint checks:

```bash
pytest
ruff check .
ruff format --check .
```

## Example: submit a diagnostic trace

The API accepts a normalized trace. The schema is intentionally provider-neutral.

```bash
curl -X POST http://127.0.0.1:8000/v1/diagnostics \
  -H "Content-Type: application/json" \
  -d '{
    "trace_id": "demo-001",
    "question": "What is the invoice payment status?",
    "retrieved_chunks": [],
    "answer": "I could not find supporting information.",
    "metadata": {"provider": "demo"}
  }'
```

The response reports findings with stable anomaly codes, severity, evidence and recommended next actions. Do not send sensitive production content to a public demo or untrusted environment.

## Design principles

- **Evidence before explanation:** every finding should be traceable to observable data.
- **No false certainty:** missing evidence is reported as unknown, not misclassified as failure.
- **Human-governed remediation:** recommendations are advisory until explicitly approved.
- **Reproducible evaluation:** compare baseline and candidate configurations on the same test cases.
- **Provider neutrality:** keep LLM, embedding and reranking providers replaceable.
- **Security and privacy:** minimize trace data, redact secrets and preserve tenant/document authorization boundaries.

## Who is this for?

- Developers building RAG applications.
- AI engineers investigating retrieval and answer-quality problems.
- Platform teams operating multiple RAG pipelines.
- Researchers evaluating RAG reliability and self-correction methods.
- Organizations that need auditable, controlled improvement workflows.

## Get involved

We welcome contributions in anomaly detection, evaluation methodology, framework adapters, documentation, examples, security and UI.

- **Found a bug?** [Open an issue](https://github.com/masterzirconAI/RAGAIDOCTOR/issues/new).
- **Have an idea?** Start a [Discussion](https://github.com/masterzirconAI/RAGAIDOCTOR/discussions) if enabled, or open an issue describing the use case.
- **Want to contribute?** Read [CONTRIBUTING.md](CONTRIBUTING.md) and check the roadmap.
- **Security concern?** Follow [SECURITY.md](SECURITY.md); do not publish vulnerabilities in an issue.

When reporting an anomaly, include a minimal reproducible example, expected behavior, observed behavior and sanitized trace evidence. Never include API keys, access tokens, personal data or confidential documents.

## Roadmap

The project is being built in stages: diagnostic foundation → root-cause intelligence → isolated repair experiments → dashboard and enterprise controls. See [ROADMAP.md](docs/ROADMAP.md) for implementation status.

## License

Apache License 2.0. See [LICENSE](LICENSE).

---

**RAG AI Doctor is a community project.** Star the repository to follow its progress, open an issue to propose a capability, or contribute a detector or integration.
