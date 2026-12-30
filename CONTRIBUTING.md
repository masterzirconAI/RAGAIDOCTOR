# Contributing to RAG AI Doctor

Thanks for your interest in improving RAG reliability.

## Ways to contribute

- Add deterministic anomaly detectors with tests.
- Improve trace normalization and framework adapters.
- Build evaluation datasets and reproducible benchmarks.
- Improve root-cause explanations and evidence quality.
- Add safe repair experiment operators.
- Improve documentation, examples and developer experience.

## Development setup

Use Python 3.11+.

```bash
git clone https://github.com/masterzirconAI/RAGAIDOCTOR.git
cd RAGAIDOCTOR
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\Activate.ps1
pip install -e ".[dev]"
pytest
ruff check .
ruff format --check .
```

## Pull request expectations

1. Open an issue for significant changes so the design can be discussed.
2. Keep changes focused and compatible with the public trace contract.
3. Add tests for normal, edge and invalid-input cases.
4. Document detector limitations and the evidence it uses.
5. Never add secrets, customer data or unredacted production traces.
6. Do not introduce production-changing behavior without explicit approval and rollback design.

## Detector design checklist

- Is the detector based on observable evidence?
- Does it handle missing data without inventing a failure?
- Is its anomaly code stable and documented?
- Does it explain why it emitted a finding?
- Are thresholds configurable and tested?
- Does it avoid sending data to external services?

## Code style

Use type hints, clear names, small modules and Ruff. Keep provider-specific behavior inside adapters. Keep diagnostic logic deterministic wherever practical.
