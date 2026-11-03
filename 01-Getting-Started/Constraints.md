# Project Constraints

> **Status: current development policy, updated 2026-10-29.** Source/tests establish implemented behavior. Root `AGENTS.md` governs repository work. The sole target design is `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the independent nested docs repository.

## Product and architecture

- Pure Python, Python 3.10+, read-only package parsing. An external agent can consume output; the parser does not depend on an AI model.
- Every export remains addressable in the package document. Object-scoped semantics preserve the envelope.
- Improve the existing Blueprint analysis/output with the smallest evidenced change. Preserve nodes, pins, links, member identity, and uncertainty.
- Current output is one full v4 document (`format_version: "4.0"`), modes `normal` and `debug`. The frozen schema is `tests/package_document_v4.schema.json` in the main repository.
- Any necessary contract extension follows the canonical design's decision process. No separate logic-report format, view/paging surface, or new agent service is introduced by the current direction.
- C++/Verse generation, macro expansion, binary writing, general SchemaProvider, and full Zen body decoding are not part of the current Blueprint improvement work.

## Development

Use UE source for format and node rules, current code and strict real-sample assertions for capability claims. Validate ranges/counts/allocations and preserve unknown/opaque/partial states. Prefer shared code and the standard library.

Read test, module, line, and artifact-size budgets from current configuration. A dated suite result does not establish current support or cross-platform verification. Documentation changes use documentation checks; implementation uses the relevant regressions and required gates.

Root `temp/` is for investigation output. Main, docs, and wiki have separate Git histories; preserve unrelated work. Check the current CI whitelist before release commits. Commit/push/merge/worktree cleanup follow the user's applicable authorization.

## Authority and history

Current guidance: root `AGENTS.md`, `docs/reference/agent-dev-reference.md`, and the canonical design. Old plans, report proposals, mixed v3/C++ specifications, and past test counts are historical evidence, not an automatic execution queue.
