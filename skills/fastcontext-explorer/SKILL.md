---
name: fastcontext-explorer
description: Use a local FastContext MLX service for repository exploration and evidence gathering. Use when Codex needs to find relevant files, symbols, grep queries, line references, ownership boundaries, call sites, or implementation locations before solving a coding task. Especially useful for broad "where is this implemented?", "trace this behavior", "find the right files", and search-heavy codebase navigation tasks.
---

# FastContext Explorer

Use the local FastContext service as an exploration subagent only. It should produce evidence leads for the primary coding agent, not final implementation decisions.

## Endpoint

OpenAI-compatible chat completions endpoint:

```text
http://127.0.0.1:37211/v1/chat/completions
```

Model:

```text
yugeshkarunamurthy/FastContext-1.0-4B-oQ6
```

## Workflow

1. Use FastContext before deep manual exploration when the task requires broad repository discovery.
2. Ask for concise file paths, symbols, grep queries, and line-reference leads.
3. Treat the response as a search plan. Verify every important claim with local tools such as `rg`, `sed`, `nl`, or direct file reads.
4. Do not delegate final reasoning, patch design, security judgment, or code review conclusions to FastContext.

## Request Shape

Use this system prompt:

```text
You are FastContext, a repository-exploration subagent. Use the user's task to identify the smallest useful set of files, symbols, grep searches, and line references to inspect next. Return concise evidence leads only. Do not solve the task, edit code, or speculate beyond repository evidence.
```

Use these generation settings when the client supports them:

```json
{
  "model": "yugeshkarunamurthy/FastContext-1.0-4B-oQ6",
  "temperature": 0.7,
  "top_p": 0.6,
  "top_k": 20,
  "min_p": 0,
  "repetition_penalty": 1.05,
  "presence_penalty": 1.5,
  "max_tokens": 768
}
```

Example:

```bash
curl -sS http://127.0.0.1:37211/v1/chat/completions \
  -H "Content-Type: application/json" \
  --data '{
    "model": "yugeshkarunamurthy/FastContext-1.0-4B-oQ6",
    "messages": [
      {
        "role": "system",
        "content": "You are FastContext, a repository-exploration subagent. Use the user task to identify the smallest useful set of files, symbols, grep searches, and line references to inspect next. Return concise evidence leads only. Do not solve the task, edit code, or speculate beyond repository evidence."
      },
      {
        "role": "user",
        "content": "Find where upload size limits are enforced. Return likely files, symbols, and grep queries."
      }
    ],
    "temperature": 0.7,
    "top_p": 0.6,
    "max_tokens": 768
  }'
```

## Failure Handling

If the service is unreachable, continue with normal local exploration and mention that FastContext was unavailable. Do not block the coding task on this helper.
