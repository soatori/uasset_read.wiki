# Testing Guide

> **Status: current — sample-first suite.** Architecture acceptance is defined in
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
> repository. Source and collected tests override any count written on a wiki
> page, including the ones below.

## Layout

The suite is **two root-level test modules** plus fixtures (enforced:
`tests/test_size_baseline.py` asserts at most two tracked `test_*.py` files, and
`tests/conftest.py` caps collection at 100 items). The subdirectory trees this
page used to list (`tests/core/`, `tests/kismet/`, `tests/renderers/`,
`tests/semantic/`, `tests/temp/`) **do not exist**, and `tests/contract/`,
`tests/v2/`, `tests/test_core.py`, `tests/test_blueprint_decode.py` and
`tests/test_blueprint_graph.py` were deleted deliberately with the 2026-09-28
sample-first baseline — do not re-add them as a duplicate suite.

| Path | Role |
|------|------|
| `tests/test_samples.py` | Sample-first behavior baseline: manifest closure, real-sample parse/golden/capability checks, quality baseline gates, container & sidecar aggregates, v4 normal/debug parity |
| `tests/test_size_baseline.py` | Size ratchet guard (src/docs/tests line ceilings + test-module count limit), see [Size ratchet](#size-ratchet) |
| `tests/conftest.py` | collection-budget hook only (≤ 100 items); no fixtures |
| `tests/samples/` | `.uasset` sample files + `manifest.json` (no Python test code) |
| `tests/size-baseline.json` | Ratchet ceilings for the guard above |

## Running tests

```bash
python -m pytest -q                  # whole suite (testpaths = tests)
python -m pytest tests/test_samples.py -v
python -m ruff check src tests       # configured linter (line-length 120, py310)
```

Both pytest commands and the ruff command were verified against this checkout;
at the time of writing the suite collects **98 tests** and `ruff check src
tests` reports all checks passed. Test counts drift, so treat that number as a
snapshot, not an assertion.

To run the CLI module directly you need the source root on the path, because
the package is not installed and lives under `src/`:

```bash
PYTHONPATH=src python -m uasset_read --help
```

## Configuration

`pytest.ini` is the whole test configuration:

```ini
addopts = --import-mode=importlib -p no:cacheprovider
testpaths = tests
pythonpath = src
```

Consequences worth knowing:

- `pythonpath = src` is why pytest imports `uasset_read` without an install
  step, while a bare `python -m uasset_read` does not.
- `-p no:cacheprovider` suppresses a Windows cache error, and as a side effect
  disables `--lf` / `--ff`, which CI does not use.
- There is **no marker registration** in this file. No custom markers are in
  use — the only marker applied anywhere in the suite is
  `@pytest.mark.parametrize`. Commands such as `-m integration` or
  `-m "not slow"` select nothing here and should not be documented as if they
  worked.
- `--cov=uasset_read` is not part of the workflow: `pytest-cov` is not a
  project dependency and the option fails. Coverage is evidence, not a
  substitute for boundary and structural assertions.

## Size ratchet

`tests/test_size_baseline.py` compares tracked files (`git ls-files -z`, so
non-ASCII paths are not silently dropped) against `tests/size-baseline.json`,
which carries a `min_files` floor and a `max_lines` ceiling per area
(`src_python`, `tests_python`, `docs_markdown`) plus a `wheel_bytes` ceiling.

Both directions fail: exceeding `max_lines`, or falling below `min_files`. The
baseline note is explicit that ceilings are raised only as a deliberate,
reviewable diff when growth is intended, and **tightened after a deletion
wave**. So when you intentionally delete documentation or modules, update
`tests/size-baseline.json` in the same change; otherwise a docs-cleanup commit
trips `test_docs_tree_within_baseline`.

## Fixtures and known gaps

`tests/samples/manifest.json` currently records **66 samples**, **3 golden
files**, and **7 fixture gaps**. Gating state per gap (kept in step by
`test_fixture_gap_statuses_pin_the_capability_boundary`):

| Gap | Status | Blocks |
|-----|--------|--------|
| `zen_package` | missing | Zen reader (`PackageInfo.layout` can only be `legacy` today) |
| `iostore_container` | partial | `.ucas` chunk extraction / Zen bodies (TOC + directory index only) |
| `pak_container` | missing | container streaming (the tracked `.pak` is an IoStore-wrapper negative case) |
| `sidecar_files` | available | — (covered) |
| `unversioned_properties` | partial | cooked/Zen unversioned path (editor-saved + `.usmap` only) |
| `curve_table` | available | — (covered) |
| `no_b_is_asset_package` | covered | — (covered by `uasset_rs_UE410_SimpleRefsSoftRef.uasset`) |

Do not write a test that asserts behavior for a missing fixture, and do not
invent a sample filename: name only files present in the manifest.

## Verification requirements

- Parser changes require a focused strict regression plus relevant
  real-sample coverage.
- Version and asset-support claims require UE source evidence **and** a real
  fixture; external parsers are corroboration, not proof.
- Aggregate tests must not swallow broad exceptions.
- Use bounded reads and validated counts at binary trust boundaries, so a
  corrupt header cannot allocate unbounded memory in a test or in production.

**Related**: [[07-Dev-Guide/Contributing|Contributing]] · [[07-Dev-Guide/Public-API|Public-API]] ·
[[06-Output/CLI|CLI]]
