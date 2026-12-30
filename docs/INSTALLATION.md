# Installation and Deployment

RAG AI Doctor is designed for three delivery modes: a standalone service, a developer CLI/SDK, and an optional agent skill. This repository is in early development; the target interfaces below must not be mistaken for released packages.

## Local service

Requirements: Python 3.11+.

```bash
git clone https://github.com/masterzirconAI/RAGAIDOCTOR.git
cd RAGAIDOCTOR
python -m venv .venv
# Windows PowerShell:
.venv\\Scripts\\Activate.ps1
# macOS / Linux:
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn rag_doctor.api.main:app --host 127.0.0.1 --port 8000
```

API docs: http://127.0.0.1:8000/docs

## Container installation

A published Docker image and compose deployment are planned. Until then, do not treat container deployment as a supported release. Never expose an unauthenticated diagnostic API to the public internet.

## CLI and Python SDK

The CLI and SDK are planned. The intended developer experience will resemble:

```bash
rag-doctor analyze trace.json
rag-doctor report --trace-id <trace-id>
```

```python
from rag_doctor import Client

client = Client(base_url="http://127.0.0.1:8000")
report = client.diagnose(trace)
```

These are target interfaces, not currently released commands.

## Agent skill

The portable skill definition is located at [skills/rag-ai-doctor/SKILL.md](../skills/rag-ai-doctor/SKILL.md). It documents how a compatible agent invokes the service and interprets results.

The skill is an integration surface, not the diagnostic engine. It must not contain credentials or bypass API authentication, authorization, tenant boundaries or audit controls. Configure endpoints and credentials securely in the agent host.

## Production checklist

Before production use, implement:
- Authentication and role-based authorization.
- TLS, network restrictions and rate limits.
- Tenant and document-level access controls.
- Trace redaction and retention/deletion policies.
- Encryption at rest and in transit.
- Audit logs, backups and rollback.
- Secret management and provider egress controls.

The initial diagnostic API is a development foundation, not a production-hardened service.
