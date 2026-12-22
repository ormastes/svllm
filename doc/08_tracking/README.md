# Tracking — `svllm`

Canonical SDN tracking databases for `ormastes/svllm`:

- Bugs: `bug/bug_db.sdn` (frozen base) and `bug/db/<id>.sdn` (per-bug shards)
- TODOs: `todo/todo_db.sdn`
- Features: `feature/feature_db.sdn`

## Provenance from `ormastes/simple`
- Tracking DB export (`2026-12-22`, `ormastes/simple` `release/1.0.0` @ `a7bb701a511bfa6c9ddd6ee4420df80fff72f54e` via `simple tracking migrate-repo --mode=export`): exported **0** bugs, **0** TODOs, and **1** feature (`FR-LLM-RUNTIME-0002`, svLLM NVFS streaming adapters).
- Host `llm_runtime` / Torch interface features (`FR-LLM-RUNTIME-0001`, `FR-LLM-RUNTIME-0003`) remain tracked in `ormastes/simple`.
