# Contributing Guidelines

> **Status: current.** Repository-wide rules are in `AGENTS.md` in the main
> repository. The target architecture is
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
> repository — a design baseline, not a description of what is implemented.
> When this page and `src/` disagree, `src/` and the tests win.

## Development direction

For a new plan, first read the canonical design's 2026-10-29 revision and `docs/reference/agent-dev-reference.md`. Reuse existing Blueprint analysis and package output, preserve node/pin/link evidence, and implement one demonstrated gap at a time. The separate logic-report proposal is superseded; a necessary public-field change requires an explicit contract decision. Past plans and test counts are evidence, not an execution queue.

## Code Style

- **Python**: 3.10+ (ruff `target-version = "py310"`), `match/case`, type annotations
- **Line length**: 120 (`[tool.ruff]` in `pyproject.toml`)
- **Layout**: src layout — the package lives in `src/uasset_read/`
- **Comments and messages**: English is the convention, but current source is
  not uniformly English (some docstrings in `src/uasset_read/cli.py` are
  Chinese). Write new code in English; do not treat existing mixed language as
  a licence to widen it.
- **Logging**: library code returns structured diagnostics and must not
  configure process-global logging.

## Git Workflow

- CI runs on `push` and `pull_request` targeting **`master`**
  (`.github/workflows/ci.yml`). Development in this repo has been happening on
  a release-line branch (`dev-0.6.1`), so do not hardcode "develop" as the
  integration branch — check the live branch set.
- Commit format: `<type>: <description>` (feat, fix, refactor, test, docs,
  chore, release).
- Preserve unrelated work in a dirty tree: this repository has had concurrent
  editing sessions, so re-read a file immediately before editing it.

## Branch file whitelist

`ci.yml` enforces a whitelist of paths allowed on `master` and rejects
forbidden prefixes, which include `wiki/`, `temp/`, `scripts/`,
`docs/guides/`, `docs/reports/`, `docs/superpowers/`, `.claude/workflows/`,
`.claude/agents/` and `docs/mcp-config/`. Practical consequences:

- The wiki is a **separate repository** (`uasset_read.wiki`); wiki edits are
  never committed to the main tree, and `wiki/` must stay ignored there.
- Scratch scripts and generated investigation output belong under `temp/` and
  must not become runtime dependencies.
- Match the patterns with `core.quotepath=false` in mind: non-ASCII paths are
  escaped by default, which historically let a forbidden file slip past the
  anchors, so use `-z` where the tooling supports it.

## Dependency Rules

- Prefer the standard library and existing project code.
- Optional capabilities stay behind a documented capability boundary and must
  degrade gracefully: `compression` is the one declared optional-dependency
  group (`brotli`, `zstandard`) in `pyproject.toml`.
- Encryption and MCP support are **not** implemented; there is no MCP adapter,
  and `src/uasset_read/agent_tools.py` is transport-agnostic on purpose.
  Do not add a dependency for either without an approved design.
- A mandatory dependency requires documented maintenance value, license
  review, and cross-platform CI evidence.
- Missing optional dependencies must not break core imports or package
  metadata inspection.

## Development Commands

```bash
python -m pytest -q                  # suite (pytest.ini sets testpaths = tests)
python -m pytest tests/test_samples.py -v
python -m ruff check src tests       # configured linter
PYTHONPATH=src python -m uasset_read --help
```

The first three were verified against this checkout. `python -m uasset_read`
needs `PYTHONPATH=src` only because the package is not installed; pytest
resolves it through `pythonpath = src` in `pytest.ini`. There is no `run.py`,
coverage is not wired up (`pytest-cov` is not a dependency), and no custom
pytest markers exist, so `-m` selection is not a supported workflow — see
[[07-Dev-Guide/Testing|Testing]].

## Test Infrastructure

The test baseline is the three-module sample-first suite: `tests/test_samples.py`,
`tests/test_size_baseline.py`, and `tests/test_version_context.py` (enforced by
the size baseline's three-module limit). `tests/contract/`, `tests/v2/`, `tests/test_core.py`,
`tests/test_blueprint_decode.py` and `tests/test_blueprint_graph.py` were removed
and must not be reinstated as a parallel suite; the `tests/core/`,
`tests/kismet/`, `tests/renderers/` and
`tests/semantic/` directories this page previously listed never existed in the
current layout. Issue-specific regressions belong in the existing root test files
unless a new permanent file is justified.

- Do not encode exact test-file counts as a permanent rule.
- `tests/test_size_baseline.py` ratchets tracked file counts and line totals
  for `src/` and `tests/` against `tests/size-baseline.json`; both
  growth past a ceiling and deletion below a floor fail. When you deliberately
  delete modules, tighten that JSON in the same change. (`docs/` is an
  independent repository and is not ratcheted here.)
- Modify benchmark tests only after user confirmation, and do not swallow
  broad exceptions in aggregate tests.

## Documentation Discipline

- New designs state `Target`, `Current-state`, `Historical`, or `Superseded`
  near the top; superseded repository-wide designs move to
  `docs/designs/archive/`, while historical documents stay in place with a
  banner.
- Binary format facts live in `docs/formats/`, product design in
  `docs/designs/`, the entry point in `README.md`, user guidance in this Wiki, and Agent guidance
  in `AGENTS.md` plus `docs/reference/agent-dev-reference.md`.
- Do not update README features or wiki API examples until source and tests
  support the claim. Equally, do not leave finished work described as
  still-target: that is a defect, not a conservative choice.
- Do not hardcode a developer's UE checkout path in committed documentation;
  use paths relative to the Unreal Engine source root.

## CodeGraph Usage

`.codegraph/` is present in this checkout, so use CodeGraph before broad text
search when answering structural questions. These are tools supplied by the
CodeGraph extension, not APIs of this package:

| Question | Tool |
|----------|------|
| "Where is X defined?" | `codegraph_search` |
| "Who calls Y?" | `codegraph_callers` |
| "How does X reach Y?" | `codegraph_trace` |
| "What would break?" | `codegraph_impact` |

**Related**: [[07-Dev-Guide/Testing|Testing]] · [[01-Getting-Started/Constraints|Constraints]] ·
[[07-Dev-Guide/Public-API|Public-API]]
