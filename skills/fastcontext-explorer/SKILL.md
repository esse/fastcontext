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

Use the local FastContext service proactively for broad repository exploration. Treat its output as a hypothesis list. Paths, symbols, and filenames may be hallucinated, so verify every useful lead with local repository tools before relying on it.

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

1. Use FastContext before deep manual exploration when the task requires broad repository discovery, unfamiliar code navigation, debugging across modules, or code review with missing context.
2. Ask for concise file paths, symbols, grep queries, and line-reference leads.
3. Treat the response as a search plan, not repository truth. Immediately verify paths and symbols with local tools such as `rg`, `rg --files`, `sed`, `nl`, or direct file reads.
4. Do not delegate final reasoning, patch design, security judgment, or code review conclusions to FastContext.

## Verification Rule

Never cite or act on a FastContext path, symbol, or call site until it has been confirmed locally. If a suggested path does not exist, use the accompanying grep queries or symbol names to find the real implementation. Prefer verified repository evidence over FastContext's wording.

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
