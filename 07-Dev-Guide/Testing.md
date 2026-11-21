# Testing Guide

> **Status: current workflow, updated 2026-10-29.** Current source/configuration defines the suite. The canonical target is `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the independent nested docs repository.

## Evidence

- Real samples and sidecars are registered in `tests/samples/manifest.json`.
- `tests/test_samples.py` verifies sample behavior, package output, capability and quality boundaries.
- Existing specialized test modules are discovered in the current tree; their presence is not constrained by the old migration list.
- `tests/conftest.py` defines the collection budget. `tests/test_size_baseline.py` and `tests/size-baseline.json` define size/module limits. Read these files; do not copy an old numeric limit from the Wiki.
- The public schema is `tests/package_document_v4.schema.json`. Output checks cover both modes, evidence parity, and producer consistency.

## Running checks

```bash
python -m pytest tests/test_samples.py::test_v4_public_output_contract -q
python -m pytest tests/test_samples.py::test_helm_blueprint_variable_set_pins_decode -q
python -m pytest -q
```

Choose checks appropriate to the actual change. Documentation-only changes use diff/link/assertion checks. Source/test changes run their regressions and required gates; a full suite is useful when required by the change or requested, not automatically for an explanation.

On Windows use a working environment and keep pytest artifacts under root `temp/`, for example `--basetemp temp/pytest-verification`. Document the actual Python version, platform, command and result. Do not treat a historical successful run as a current result or require a stale machine-specific version.

Run the quality baseline with
`python -m pytest tests/test_samples.py -k quality_baseline`. For the larger
opt-in ALS fixture, set `UASSET_QUALITY_OPT_IN=1` before running the same command
(`$env:UASSET_QUALITY_OPT_IN = "1"` in PowerShell). To measure coverage, install
`pytest-cov` and run `python -m pytest tests/ --cov=uasset_read`.

## Blueprint acceptance

Pin endpoints and direction, parameter sources, defaults versus active connections, ambiguous identities, unsupported nodes, and normal/debug consistency need strict assertions. Controlled boundary inputs supplement real fixtures; they do not prove real-asset support. Parse success, a graph count, or schema validity alone cannot prove semantic completeness.

Add the smallest meaningful regression in the existing test layout. Temporary probes stay under root `temp/`. Do not create parallel legacy suites, swallow broad exceptions, or turn missing fixtures into false coverage.
