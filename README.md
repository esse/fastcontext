# FastContext Local MLX Service

Run `yugeshkarunamurthy/FastContext-1.0-4B-oQ6` locally on Apple Silicon through `mlx-lm` and expose it as an OpenAI-compatible API for repository exploration.

FastContext is intended as an exploration helper for coding agents. Use it to find files, symbols, grep queries, and line references. Do not use it as the primary implementation or code review model.

## Requirements

- Apple Silicon Mac
- macOS with `launchd`
- `uv`
- At least 4 GB free disk space for the model cache, plus operational headroom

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

## Verify

```bash
/opt/fastcontext/bin/fastcontext-smoke-test
```

The API listens at:

```text
http://127.0.0.1:37211/v1
```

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
FASTCONTEXT_MODEL=yugeshkarunamurthy/FastContext-1.0-4B-oQ6 ./scripts/fastcontext-server
```

Defaults:

```text
FASTCONTEXT_MODEL=yugeshkarunamurthy/FastContext-1.0-4B-oQ6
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
- Before using `Explore(...)` or broad manual repository scanning, use the `fastcontext-explorer` skill / local FastContext service first to get candidate files, symbols, and grep queries. Treat FastContext output as hypotheses only; verify every suggested path or symbol with `rg`, `rg --files`, or direct file reads before relying on it.
```

The skill tells the agent to use this local FastContext service only for repository exploration and evidence gathering.

If your agent does not support skills, add this exact snippet to your global `CLAUDE.md` instead:

````markdown
## Local FastContext Explorer

When a task needs broad repository exploration, file discovery, call-site tracing, ownership mapping, or "where is this implemented?" investigation, use the local FastContext service as an exploration helper before final reasoning.

FastContext endpoint:

```text
http://127.0.0.1:37211/v1
```

Model:

```text
yugeshkarunamurthy/FastContext-1.0-4B-oQ6
```

Use FastContext only for repository discovery and evidence gathering. Ask it for concise file paths, symbols, grep queries, and line-reference leads. Do not ask it to make final architectural decisions, write patches, or replace the primary coding model.

Suggested system prompt:

```text
You are FastContext, a repository-exploration subagent. Use the user's task to identify the smallest useful set of files, symbols, grep searches, and line references to inspect next. Return concise evidence leads only. Do not solve the task, edit code, or speculate beyond repository evidence.
```

Recommended request settings:

```json
{
  "model": "yugeshkarunamurthy/FastContext-1.0-4B-oQ6",
  "temperature": 0.7,
  "top_p": 0.6,
  "top_k": 20,
  "min_p": 0,
  "repetition_penalty": 1.05,
  "presence_penalty": 1.5
}
```
````
