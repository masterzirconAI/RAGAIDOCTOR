# Roadmap

The roadmap records intent. A checkbox is marked complete only when code, tests and documentation are present.

## Phase 0 — Public engineering foundation
- [x] Publish project purpose and contribution guide
- [x] Define architecture and trace contract
- [x] Implement diagnostic API foundation
- [x] Add deterministic anomaly checks
- [x] Add unit and API tests
- [x] Add CI workflow

## Phase 1 — Diagnostic MVP
- [ ] Persist traces and findings with retention controls
- [ ] Add authentication, authorization and tenant isolation
- [ ] Add evaluation datasets and replay runner
- [ ] Add analyzer plugin interface
- [ ] Add LangChain and LlamaIndex adapters
- [ ] Export JSON diagnostic reports
- [ ] Add configurable detector thresholds

## Phase 2 — Root-cause intelligence
- [ ] Evidence-linked root-cause hypotheses
- [ ] Pluggable LLM gateway (optional, disabled by default)
- [ ] Configuration and prompt snapshots
- [ ] Human review and feedback workflow

## Phase 3 — Repair experiments
- [ ] Candidate configuration generation
- [ ] Chunking and retrieval experiment operators
- [ ] Baseline/candidate comparison
- [ ] Quality, latency, cost and security guardrails
- [ ] Approval and rollback workflow

## Phase 4 — Community and product
- [ ] React dashboard
- [ ] Multi-project and multi-tenant management
- [ ] RBAC, audit and data retention
- [ ] Additional framework, vector-store and observability adapters
- [ ] Deployment guides and enterprise options

## Release policy

A feature is not complete because it appears in a diagram or README. It must be implemented, tested, documented and safe under failure.
