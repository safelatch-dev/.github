# Latch Dev (`safelatch-dev`)

**Deterministic, zero-dependency plugins for AI coding agents across Antigravity, Claude Code, Cursor, and Codex.**

Every tool we ship follows the same engineering baseline: **zero runtime dependencies**, **zero network telemetry**, **SHA-256 verified rollback**, and **native coexistence** across editors and CI.

## Plugin Suite

| Plugin | Focus | 10-Second Zero-Install Trial | Surfaces |
| :--- | :--- | :--- | :--- |
| **[SafeLatch](https://github.com/safelatch-dev/safelatch)** | Offline security & capability audit, shell-aware pre-write snapshot rewind, and `PreToolUse` runtime guard | `npx -y safelatch@0.3.2 audit --workspace .` | Antigravity · Claude Code · Cursor · GitHub Actions (`sarif-category: safelatch`) |
| **[CtxLatch](https://github.com/safelatch-dev/ctxlatch)** | Turn-0 context token X-Ray, zero-FP rule/skill dead-link linter, reversible workspace MCP profiles, and interactive `ui://` side-pane switchboard | `npx -y ctxlatch@0.1.0 xray` | Antigravity (`SEP-1865` UI) · Claude Code · Cursor · Codex · GitHub Actions (`sarif-category: ctxlatch`) |

## Running Both Together

`SafeLatch` and `CtxLatch` share zero conflicting hooks (`CtxLatch` never registers `PreToolUse` and stays 0-token silent on `SessionStart` when healthy) and use distinct SARIF categories (`safelatch` and `ctxlatch`), so both run cleanly side by side locally and in the same GitHub Actions workflow.