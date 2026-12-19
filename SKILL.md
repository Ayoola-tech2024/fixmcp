---
name: fixmcp
description: Diagnose and repair broken MCP server configurations and error -32001 timeouts across Claude Code, Claude Desktop, Cursor, VS Code, opencode, and Codex CLI via CLI or stdio MCP tools.
version: 0.2.0
license: MIT
homepage: https://github.com/Ayoola-tech2024/fixmcp
repository: https://github.com/Ayoola-tech2024/fixmcp
tags:
  - mcp
  - model-context-protocol
  - diagnostics
  - troubleshooting
  - claude-code
  - claude-desktop
  - cursor
  - vscode
  - opencode
  - codex
requirements:
  - node >= 20
---

# fixmcp

Cross-agent MCP configuration doctor and diagnostic stdio MCP server. Discovers local MCP configs across 6 AI coding agents, runs static checks and real JSON-RPC `initialize` + `tools/list` handshakes, and safely rewrites fragile `npx -y <pkg>@latest` entries to already-installed local Node script paths (with `.fixmcp.bak` backups).

## When to Use

- An agent reports `MCP error -32001: Request timed out` or tools silently fail to load.
- You need to verify whether stdio commands resolve on `PATH`, required `${VAR}` environment variables exist, or HTTP/SSE MCP endpoints are reachable.
- You want to audit MCP configs across multiple agents in one command or expose self-diagnostic MCP tools to an agent.

## Installation & Requirements

- **Runtime:** Node.js `>= 20` (no account or external service; runs locally).
- **Zero-install CLI:** `npx fixmcp`
- **Global install:** `npm install -g fixmcp`
- **MCP stdio server mode:**

```json
{
  "mcpServers": {
    "fixmcp": {
      "command": "npx",
      "args": ["-y", "fixmcp", "serve"]
    }
  }
}
```

## CLI Commands & Flags

```text
fixmcp [options]
fixmcp serve              start as an MCP stdio server (JSON-RPC 2.0)
```

| Flag | Default | Description |
|---|---|---|
| `--serve`, `--mcp` | `false` | Start as an MCP stdio server (also triggered by positional `serve` or `mcp`). |
| `--json` | `false` | Emit machine-readable `ScanSummary` JSON (`results`, `configsFound`, `errors`, `warnings`). |
| `--fix` | `false` | Rewrite fragile `npx` entries to installed global Node script paths after writing `<file>.fixmcp.bak`. |
| `--no-handshake` | `false` | Skip spawning stdio servers (run static checks only). |
| `--timeout <ms>` | `8000` | Per-server handshake timeout in milliseconds (minimum clamped to `500`). |
| `-h`, `--help` | `false` | Print usage help and exit `0`. |

### Recommended Agent CLI Workflow

```bash
# 1. Diagnose all local agent configs as structured JSON
npx fixmcp --json

# 2. Apply safe rewrites for plain-JSON configs (writes .fixmcp.bak backups first)
npx fixmcp --fix

# 3. Re-run without --fix to verify servers handshake cleanly
npx fixmcp
```

## Diagnostic Checks

| Check | Transport | What It Detects |
|---|---|---|
| `command-resolution` | stdio | Commands missing from `PATH`, missing script files, and unpinned `npx <pkg>@latest` registry round-trips. |
| `handshake` | stdio | Live JSON-RPC `initialize` + `tools/list` probe; reports latency, discovered tool count, and `stderr` tail on failure. |
| `network` | http / sse | Unreachable endpoints (DNS, connection refused, timeout) with OS error details. |
| `env-check` | stdio / http / sse | `${VAR}` references pointing to unset environment variables. |
| `patterns` | stdio / http / sse | Footguns such as `npx` without `-y` (interactive hang) and unsupported `timeout` settings in Claude Desktop. |
| `duplicates` | stdio / http / sse | Same server name configured across multiple agents. |

## Supported Agent Config Targets

| Agent ID | Label | Config Paths | Format | Auto-fix (`--fix`) |
|---|---|---|---|---|
| `claude-code` | Claude Code | `~/.claude.json` | JSON | Yes |
| `claude-desktop` | Claude Desktop | `<appData>/Claude/claude_desktop_config.json`, `~/.config/Claude/claude_desktop_config.json` | JSON | Yes |
| `cursor` | Cursor | `~/.cursor/mcp.json` | JSON | Yes |
| `vscode` | VS Code | `<appData>/Code/User/mcp.json` | JSON | Yes |
| `opencode` | opencode | `~/.config/opencode/opencode.jsonc`, `~/.config/opencode/opencode.json` | JSONC | Report-only |
| `codex` | Codex CLI | `~/.codex/config.toml` | TOML | Report-only |

`<appData>` resolves to `%APPDATA%` on Windows, `~/Library/Application Support` on macOS, or `~/.config` on Linux. JSONC/TOML configs are never rewritten automatically to avoid losing comments or formatting.

## MCP Server Interface (`fixmcp serve`)

### Tools

- **`diagnose_mcp_configs`** (read-only, idempotent) — Scan all local agent configs and run static checks plus optional live stdio handshakes.
  - Parameters: `skipHandshake?: boolean` (default `false`), `timeoutMs?: number` (default `8000`), `homeDir?: string`.
- **`test_mcp_server`** (read-only, idempotent, open-world) — Run a live `initialize` + `tools/list` handshake against one stdio command or probe an HTTP/SSE endpoint.
  - Parameters: `name?: string`, `transport?: "stdio" | "http" | "sse"` (default `"stdio"`), `command?: string`, `args?: string[]`, `url?: string`, `env?: Record<string, string>`, `timeoutMs?: number` (default `8000`).
- **`repair_mcp_configs`** (destructive when `dryRun: false`, idempotent) — Compute or apply safe rewrites for fragile `npx -y <pkg>@latest` entries in plain-JSON agent configs (writes `.fixmcp.bak` backups).
  - Parameters: `dryRun?: boolean` (default `true` — preview first), `homeDir?: string`.
- **`list_agent_config_paths`** (read-only, idempotent) — List all 6 supported agents and expected config file paths for the current OS.
  - Parameters: `homeDir?: string`.

### Resources & Prompts

- **Resource:** `fixmcp://agents/supported` (`application/json`) — Supported agents, config formats, and paths.
- **Prompt:** `troubleshoot-mcp-timeout` (optional argument: `serverName`) — Guided workflow for diagnosing `MCP error -32001` timeouts.

## Exit Codes & Troubleshooting

| Exit Code | Meaning |
|---|---|
| `0` | Healthy or warnings only (also returned by `--help`). |
| `1` | One or more findings with severity `error`. |
| `2` | Invalid CLI arguments, unknown positional command, or internal error. |

- **`--fix` reports nothing to fix:** Only plain-JSON agents (`claude-code`, `claude-desktop`, `cursor`, `vscode`) with globally installed `npx` packages are rewritten; packages not installed globally are skipped, and `opencode`/`codex` are report-only.
- **Slow scans:** Pass `--timeout <ms>` to adjust per-server wait time or `--no-handshake` for instant static-only checks.
- **Credentials required by a server:** If a server exits during handshake due to missing auth/env vars, check the finding's `detail` field for the captured `stderr` tail.
- **All diagnostics run locally:** Config contents are not uploaded anywhere; files are modified only when `--fix` (or `repair_mcp_configs` with `dryRun: false`) is explicitly invoked.
