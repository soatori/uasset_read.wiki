# Testing Guide

> **Status: current — sample-first suite.** Architecture acceptance is defined in
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
> repository. Source and collected tests override any count written on a wiki
> page, including the ones below.

## Layout

The suite is **three root-level test modules** plus fixtures (enforced:
`tests/test_size_baseline.py` asserts at most three tracked `test_*.py` files, and
`tests/conftest.py` caps collection at 111 items). The subdirectory trees this
page used to list (`tests/core/`, `tests/kismet/`, `tests/renderers/`,
`tests/semantic/`, `tests/temp/`) **do not exist**, and `tests/contract/`,
`tests/v2/`, `tests/test_core.py`, `tests/test_blueprint_decode.py` and
`tests/test_blueprint_graph.py` were deleted deliberately with the 2026-09-28
sample-first baseline — do not re-add them as a duplicate suite.

| Path | Role |
|------|------|
| `tests/test_samples.py` | Sample-first behavior baseline: manifest closure, real-sample parse/golden/capability checks, quality baseline gates, container & sidecar aggregates, v4 normal/debug parity |
| `tests/test_size_baseline.py` | Size ratchet guard (src/tests line ceilings + test-module count limit), see [Size ratchet](#size-ratchet) |
| `tests/test_version_context.py` | VersionContext binding-contract tests required by G1 §5 |
| `tests/conftest.py` | collection-budget hook only (≤ 111 items); no fixtures |
| `tests/samples/` | `.uasset` sample files + `manifest.json` (no Python test code) |
| `tests/size-baseline.json` | Ratchet ceilings for the guard above |

## Running tests

```bash
python -m pytest -q                  # whole suite (testpaths = tests)
python -m pytest tests/test_samples.py -v
python -m ruff check src tests       # configured linter (line-length 120, py310)
```

The collection budget is **111 items** and is enforced during pytest collection.
Verified 2026-10-18 on Windows + Python 3.14.7: `python -m pytest -q` passed all
111 items, and both `python -m ruff check src tests` and
`python -m pyright src/uasset_read` passed. Re-run these commands after changes.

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
(`src_python`, `tests_python`) plus a `wheel_bytes` ceiling.

Both directions fail: exceeding `max_lines`, or falling below `min_files`. The
baseline note is explicit that ceilings are raised only as a deliberate,
reviewable diff when growth is intended, and **tightened after a deletion
wave**. So when you intentionally delete modules, tighten
`tests/size-baseline.json` in the same change. The docs area was retired when
`docs/` became an independent repository — docs are not ratcheted here.

## Fixtures and known gaps

`tests/samples/manifest.json` currently records **67 samples**, **8 golden
files**, and **13 fixture gaps**. Gating state per gap (kept in step by
`test_fixture_gap_statuses_pin_the_capability_boundary`):

| Gap | Status | Blocks |
|-----|--------|--------|
| `ue4_graph_nodes` | missing | UE4 node-bearing Blueprint coverage; does not block UE5 acceptance |
| `zen_package` | not_required | No active product target; truthful boundary regression only |
| `iostore_container` | not_required | No active product target; TOC metadata only |
| `sidecar_files` | available | — (covered) |
| `unversioned_properties` | not_required | Editor `.usmap` path remains covered; cooked/Zen unversioned is excluded |
| `pak_container` | available | `PakEntrySource` extraction remains unsupported |
| `no_b_is_asset_package` | covered | — (covered by `uasset_rs_UE410_SimpleRefsSoftRef.uasset`) |
| `curve_table` | available | — (covered) |
| `skeletal_mesh` | missing | SkeletalMesh real-sample capability assertion |
| `anim_composite` | missing | AnimComposite handler capability assertion |
| `anim_layer_interface` | missing | AnimLayerInterface handler capability assertion |
| `material_function` | missing | MaterialFunction handler capability assertion |
| `material_parameter_collection` | missing | MaterialParameterCollection handler capability assertion |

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
