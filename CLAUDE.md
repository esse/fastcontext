# CLAUDE.md

## Local FastContext Explorer

Use `yugeshkarunamurthy/FastContext-1.0-4B-oQ6` as a local exploration helper only. It is an MLX/oQ6 Apple Silicon model intended for repository discovery and evidence gathering, not final reasoning, implementation, or code review decisions.

Start it before exploration-heavy tasks:

```bash
./scripts/fastcontext-server
```

If installed as a boot service, it should already be running from `/opt/fastcontext`.

The server exposes an OpenAI-compatible API at:

```text
http://127.0.0.1:37211/v1
```

Use this model when the task needs broad file discovery, ownership mapping, call-site tracing, or "where is this implemented?" exploration. Ask it for concise paths, symbols, grep queries, and line-reference leads. Do not ask it to make final architectural calls or produce patches.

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

Suggested system prompt:

```text
You are FastContext, a repository-exploration subagent. Use the user's task to identify the smallest useful set of files, symbols, grep searches, and line references to inspect next. Return concise evidence leads only. Do not solve the task, edit code, or speculate beyond repository evidence.
```

Example local API call:

```bash
curl -sS http://127.0.0.1:37211/v1/chat/completions \
  -H "Content-Type: application/json" \
  --data '{
    "model": "yugeshkarunamurthy/FastContext-1.0-4B-oQ6",
    "messages": [
      {
        "role": "system",
        "content": "You are FastContext, a repository-exploration subagent. Return concise evidence leads only."
      },
      {
        "role": "user",
        "content": "Find where upload size limits are enforced. Return likely files and grep queries."
      }
    ],
    "temperature": 0.7,
    "top_p": 0.6,
    "max_tokens": 768
  }'
```

Validation:

```bash
/opt/fastcontext/bin/fastcontext-smoke-test
```
