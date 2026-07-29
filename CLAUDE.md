# CLAUDE.md

## Local FastContext Explorer

Use `usermma/FastContext-1.0-4B-RL-mlx-8Bit` as a local exploration helper only. It is an 8-bit MLX build of the RL checkpoint, intended for repository discovery and evidence gathering, not final reasoning, implementation, or code review decisions.

FastContext is a **tool-calling explorer**, not a chat oracle. Per arXiv:2606.14066 it is designed to run inside the repository with `Read`, `Glob`, and `Grep` and iterate for up to 8 turns before emitting a `<final_answer>` block of `path:line-range` citations. Prompting the raw endpoint with a bare question gives it no repository access, and it will fabricate plausible-looking file paths and symbol names.

Always go through the runner, which supplies the tools and drives the turn loop:

```bash
/opt/fastcontext/bin/fastcontext-explore "where are upload size limits enforced?"
```

Run it from the repository root, or pass `--root /path/to/repo`. Add `--verbose` to see each tool call on stderr.

Output is a citation list:

```text
/lib/ems/uploads/limit.ex:42-58 (byte-size check)
/test/ems/uploads/limit_test.exs:101-119
```

Start the server before exploration-heavy tasks:

```bash
./scripts/fastcontext-server
```

If installed as a boot service, it should already be running from `/opt/fastcontext`. The server exposes an OpenAI-compatible API at:

```text
http://127.0.0.1:37211/v1
```

### Verification still applies

The runner constrains FastContext to paths it actually opened, which removes most confabulation, but it is still a 4B model summarising its own tool output. Confirm any citation with `rg` or a direct read before acting on it. Do not delegate patch design, security judgment, or code review conclusions to it.

Validation:

```bash
/opt/fastcontext/bin/fastcontext-smoke-test
./scripts/test-fastcontext-explore
```
