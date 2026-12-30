# RAG AI Doctor

<p align="center">
  <strong>Diagnose. Repair. Validate. Optimize.</strong><br/>
  An installable reliability service and integration skill for Retrieval-Augmented Generation (RAG) systems.
</p>

<p align="center">
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/network/members"><img alt="GitHub forks" src="https://img.shields.io/github/forks/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <a href="https://github.com/masterzirconAI/RAGAIDOCTOR/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/masterzirconAI/RAGAIDOCTOR?style=for-the-badge"></a>
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/status-early%20development-orange?style=for-the-badge">
</p>

**RAG AI Doctor** is designed as an installable reliability service and an optional AI-agent skill for diagnosing and improving existing RAG systems. It analyzes execution traces, detects evidence-backed anomalies, identifies likely root causes, recommends targeted repairs, and validates candidate changes against reproducible evaluation sets.

> **Early development:** The repository currently defines the product architecture and engineering foundation. The service, CLI, framework adapters, agent skill and automated repair workflows are being implemented in stages. Do not treat planned capabilities as released features.

## Product delivery model

RAG AI Doctor will be available through three complementary interfaces:

| Package | Target user | Purpose |
|---|---|---|
| **Standalone Service** | Platform / DevOps teams | Run diagnostics through a local or hosted HTTP API |
| **CLI + Python SDK** | Developers / AI engineers | Install, inspect traces and run diagnostics in CI/CD |
| **Agent Skill** | AI-agent users and tool orchestrators | Let an agent invoke documented diagnostic workflows through the service |

The skill is an integration surface, not the diagnostic engine itself. It calls the same service/API as the CLI and SDK. This keeps security, evidence collection, permissions and repair policies consistent.

## Why this project?

A weak RAG answer can originate in document parsing, chunking, embeddings, retrieval filters, ranking, context assembly, prompts, model behavior or missing source data. Replacing the LLM alone does not necessarily fix the cause.

RAG AI Doctor is designed to answer:

1. **What failed?** Detect a measurable anomaly in a RAG trace.
2. **Why might it have failed?** Rank root-cause hypotheses and show supporting evidence.
3. **What should change?** Recommend a targeted repair with expected trade-offs.
4. **Did the change help?** Replay the same evaluation cases and compare quality, latency and cost.

## Planned capabilities

| Capability | Purpose | Status |
|---|---|---|
| Trace ingestion contract | Normalize RAG execution evidence | Foundation |
| Deterministic anomaly checks | Detect measurable pipeline issues | Foundation |
| Diagnostic findings | Explain anomalies with evidence and recommendations | Foundation |
| Standalone service | Run diagnostics behind a local API | In progress |
| CLI and Python SDK | Integrate diagnostics into developer workflows | Planned |
| Agent skill | Invoke diagnostic workflows from compatible agents | Planned |
| Framework adapters | Connect existing RAG implementations | Planned |
| Root-cause intelligence | Rank plausible causes without inventing evidence | Planned |
| Repair experiments | Test candidate configurations in isolation | Planned |
| Evaluation and regression | Compare baseline and candidate results | Planned |
| Dashboard | Explore traces, findings and experiments | Planned |

## Architecture

```text
RAG application / framework
          |
   Trace adapters / SDK
          |
    RAG AI Doctor Service <---- CLI
          |                    Agent Skill
     Trace normalization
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

The service is designed to complement existing RAG frameworks, not replace them. See [Architecture](docs/ARCHITECTURE.md), [Anomaly catalog](docs/ANOMALY_CATALOG.md), [Installation](docs/INSTALLATION.md), [Agent Skill](skills/rag-ai-doctor/SKILL.md) and [Roadmap](docs/ROADMAP.md).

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

For container installation, deployment and agent-skill setup, see [Installation](docs/INSTALLATION.md).

## Example: submit a diagnostic trace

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

## Design principles

- **Evidence before explanation:** every finding must be traceable to observable data.
- **No false certainty:** missing evidence is reported as unknown, not misclassified as failure.
- **Human-governed remediation:** recommendations are advisory until explicitly approved.
- **Reproducible evaluation:** compare baseline and candidate configurations on the same test cases.
- **Provider neutrality:** keep LLM, embedding and reranking providers replaceable.
- **Security and privacy:** minimize trace data, redact secrets and preserve tenant/document authorization boundaries.

## Get involved

We welcome contributions in anomaly detection, evaluation methodology, framework adapters, service packaging, agent skills, documentation, examples, security and UI.

- [Open an issue](https://github.com/masterzirconAI/RAGAIDOCTOR/issues/new) to report a bug or propose a feature.
- Read [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.
- Review [SECURITY.md](SECURITY.md) before sharing trace data or reporting vulnerabilities.
- Star the repository to follow development.

Never include API keys, access tokens, personal data or confidential documents in public issues.

## License

Apache License 2.0. See [LICENSE](LICENSE).
