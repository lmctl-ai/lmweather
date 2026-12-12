# AGENTS.md

lmweather is a C++ weather and atmosphere simulation host for lmscript (the `wx` API).

## Relationships

```repo-map
repo: lmctl-ai/lmweather
depends_on: lmctl-ai/.github, lmctl-ai/lmcode-cpp, lmctl-ai/lmctl, lmctl-ai/lmplot
dependents: lmctl-ai/lmgallery
```

## Development

- Project memory: start at `durable-memory/index.md`, then open only the chapters the task needs.
  Chapter 06 covers build and test, 07 covers CI, 09 covers open items.
- Build and test: `./test.sh` (needs cmake, python3 and an lmscript compiler; `scripts/select-compiler.sh` probes it).
- Vendored SDK headers (`cpp/dslvm.hpp`, `cpp/stdlib/`, `cpp/std/`) are pinned by `sdk.lock`; update them
  only with `scripts/sync-sdk.sh`. The staging compiler's implicit std must match the pinned SDK, or
  `test.sh` fails at the host/compiler signature comparison.
- CI is `workflow_dispatch` only (`.github/workflows/ci.yml`).
- Do not commit secrets. Keep memory chapters Markdown, one h1, no emoji.
