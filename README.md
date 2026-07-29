# FastContext Local MLX Service

Run `usermma/FastContext-1.0-4B-RL-mlx-8Bit` locally on Apple Silicon through `mlx-lm` and expose it as an OpenAI-compatible API for repository exploration.

FastContext is intended as an exploration helper for coding agents. Use it to locate the files and line ranges relevant to a task. Do not use it as the primary implementation or code review model.

Per [arXiv:2606.14066](https://arxiv.org/abs/2606.14066), FastContext is a **tool-calling explorer**: it is given `Read`, `Glob`, and `Grep` inside the repository and iterates for up to 8 turns before emitting a `<final_answer>` block of `path:line-range` citations. Prompting the endpoint with a bare question gives it no repository access, and a localization model with nothing to read will emit plausible-looking but fabricated paths and symbol names. Use `fastcontext-explore` (below), which supplies the tools and drives the loop.

## Requirements

- Apple Silicon Mac
- macOS with `launchd`
- `uv`
- At least 6 GB free disk space for the model cache, plus operational headroom
- `rg` (ripgrep) on `PATH`, used by the explorer's Grep and Glob tools

Install `uv` if needed:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Install At Boot

```bash
./scripts/install-fastcontext-launchd
```

The installer:

- creates `/opt/fastcontext`
- installs runtime scripts under `/opt/fastcontext/bin`
- stores the model cache under `/opt/fastcontext/cache`
- installs a per-user LaunchAgent at `~/Library/LaunchAgents/com.venndr.fastcontext.plist`
- starts the service immediately and at future logins

If a Hugging Face cache already exists at `~/.cache/huggingface`, the installer copies it into `/opt/fastcontext/cache` by default. Disable that with:

```bash
FASTCONTEXT_COPY_CACHE=0 ./scripts/install-fastcontext-launchd
```

## Explore a repository

```bash
cd /path/to/repo
/opt/fastcontext/bin/fastcontext-explore "where are upload size limits enforced?"
```

Output is a citation list:

```text
/lib/ems/uploads/limit.ex:42-58 (byte-size check)
/test/ems/uploads/limit_test.exs:101-119
```

Options: `--root DIR` to explore a repo other than the current directory, `--verbose` to log each tool call to stderr.

The runner is Python 3 stdlib only and shells out to `rg`. Tool access is read-only and jailed to the repository root.

## Verify

```bash
/opt/fastcontext/bin/fastcontext-smoke-test   # server liveness
./scripts/test-fastcontext-explore            # runner checks, no server needed
```

The API listens at:

```text
http://127.0.0.1:37211/v1
```

Note that the raw endpoint is useful only for liveness checks. Exploration goes through `fastcontext-explore`.

## Manage

```bash
./scripts/status-fastcontext
./scripts/start-fastcontext
./scripts/stop-fastcontext
```

Logs:

```text
/opt/fastcontext/logs/fastcontext.out.log
/opt/fastcontext/logs/fastcontext.err.log
```

## Uninstall

Unload the LaunchAgent and remove its plist:

```bash
./scripts/uninstall-fastcontext-launchd
```

Also remove `/opt/fastcontext`:

```bash
FASTCONTEXT_REMOVE_INSTALL_DIR=1 ./scripts/uninstall-fastcontext-launchd
```

## Configuration

Override defaults with environment variables when installing or running:

```bash
FASTCONTEXT_PORT=8081 ./scripts/install-fastcontext-launchd
FASTCONTEXT_MODEL=usermma/FastContext-1.0-4B-RL-mlx-8Bit ./scripts/fastcontext-server
```

Defaults:

```text
FASTCONTEXT_MODEL=usermma/FastContext-1.0-4B-RL-mlx-8Bit
FASTCONTEXT_HOST=127.0.0.1
FASTCONTEXT_PORT=37211
FASTCONTEXT_INSTALL_DIR=/opt/fastcontext
HF_HOME=/opt/fastcontext/cache
```

## Agent Usage

This repo includes a portable Codex/Claude-style skill at:

```text
skills/fastcontext-explorer
```

Copy or symlink it into your agent's skills directory so it can be discovered automatically. For Codex:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/fastcontext-explorer "${CODEX_HOME:-$HOME/.codex}/skills/"
```

For Claude, prefer a real directory copy if skill discovery does not follow symlinks:

```bash
mkdir -p "$HOME/.claude/skills"
rm -rf "$HOME/.claude/skills/fastcontext-explorer"
cp -R skills/fastcontext-explorer "$HOME/.claude/skills/fastcontext-explorer"
```

Also add this clause to the `## Workflow` section of your global `~/.claude/CLAUDE.md` so Claude routes broad `Explore(...)` work through FastContext first:

```markdown
- Before using `Explore(...)` or broad manual repository scanning, run `/opt/fastcontext/bin/fastcontext-explore "<question>"` from the repository root. It returns `path:line-range` citations. Confirm any citation you rely on with `rg` or a direct read. Never prompt the FastContext endpoint directly for exploration; without tools it fabricates paths.
```

The skill tells the agent to use this local FastContext service only for repository exploration and evidence gathering.

If your agent does not support skills, add this exact snippet to your global `CLAUDE.md` instead:

````markdown
## Local FastContext Explorer

When a task needs broad repository exploration, file discovery, call-site tracing, ownership mapping, or "where is this implemented?" investigation, use the local FastContext explorer before final reasoning:

```bash
cd /path/to/repo
/opt/fastcontext/bin/fastcontext-explore "where are upload size limits enforced?"
```

It returns citations:

```text
/lib/ems/uploads/limit.ex:42-58 (byte-size check)
/test/ems/uploads/limit_test.exs:101-119
```

FastContext is a tool-calling explorer that reads the repository itself with `Read`, `Glob`, and `Grep`. Do **not** prompt `http://127.0.0.1:37211/v1/chat/completions` directly with a bare question — with no repository access it emits fabricated file paths and symbol names that look indistinguishable from real ones.

Confirm any citation with `rg` or a direct read before acting on it. Do not ask FastContext to make architectural decisions, write patches, or replace the primary coding model.
````
