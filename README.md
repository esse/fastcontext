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
http://127.0.0.1:8080/v1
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
FASTCONTEXT_PORT=8080
FASTCONTEXT_INSTALL_DIR=/opt/fastcontext
HF_HOME=/opt/fastcontext/cache
```

## Claude Usage

Copy the FastContext section from `CLAUDE.md` into your project-level Claude instructions. It tells Claude to use this local service only for repository exploration and evidence gathering.
