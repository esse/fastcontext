---
name: fastcontext-explorer
description: >-
  Proactively use the local FastContext MLX service whenever Claude/Codex needs
  to explore an unfamiliar repository or codebase before answering or editing.
  Trigger for requests like "inspect this repo", "understand this codebase",
  "figure out how this works", "where is this implemented?", "trace this
  behavior", "find the right files", "find call sites", "map ownership
  boundaries", "before changing this unfamiliar area", debugging that requires
  locating implementation paths, code review that needs broad context, and any
  search-heavy file exploration. The skill returns evidence leads: relevant
  files, symbols, grep queries, line references, call sites, and implementation
  locations.
---

# FastContext Explorer

FastContext is a tool-calling exploration agent, not a chat oracle. It reads the repository itself using `Read`, `Glob`, and `Grep`, iterating for up to 8 turns before returning `path:line-range` citations.

## Always use the runner

```bash
/opt/fastcontext/bin/fastcontext-explore "where are upload size limits enforced?"
```

Run it from the repository root, or pass `--root /path/to/repo`. Use `--verbose` to see each tool call on stderr.

Output is a citation list:

```text
/lib/ems/uploads/limit.ex:42-58 (byte-size check)
/test/ems/uploads/limit_test.exs:101-119
```

## Never prompt the raw endpoint for exploration

Calling `http://127.0.0.1:37211/v1/chat/completions` directly with a bare question gives the model **no repository access**. It is a localization model, so with nothing to read it emits statistically plausible but fabricated paths and symbol names. This failure mode is silent — the invented identifiers look exactly like real ones.

The raw endpoint is fine only for liveness checks (`fastcontext-smoke-test`).

## Workflow

1. Use `fastcontext-explore` before deep manual exploration when the task needs broad repository discovery, unfamiliar code navigation, debugging across modules, or code review with missing context.
2. Read the returned citations.
3. Confirm the ones you intend to rely on with `rg` or a direct file read. The runner keeps the model honest about paths, but it is still a 4B model summarising its own tool output.
4. Do not delegate final reasoning, patch design, security judgment, or code review conclusions to FastContext.

## Failure Handling

If the service is unreachable the runner exits with a message saying so. Continue with normal local exploration and mention that FastContext was unavailable. Do not block the coding task on this helper.

## Reference

Model: `usermma/FastContext-1.0-4B-RL-mlx-8Bit` — 8-bit MLX build of the RL checkpoint. The paper's ablation has RL improving or tying SFT in all nine end-to-end settings.

Design follows arXiv:2606.14066 — three read-only tools, at most 8 model turns, at most 6 parallel calls per turn, 1–20 citations.
