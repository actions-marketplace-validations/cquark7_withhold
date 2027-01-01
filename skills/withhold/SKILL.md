---
name: withhold
description: Manage env vars and secrets safely with the withhold CLI. Use when withhold.toml is present, running withhold commands, scanning for secrets, or handling [WITHHELD] and proxy errors.
license: MIT
compatibility: Requires the withhold CLI (https://github.com/cquark7/withhold)
---

# withhold

Secrets live off disk in the user's secret store and are declared value-free in `withhold.toml`. If `withhold` is not on `PATH`, ask the user to install it (`brew install cquark7/tap/withhold` or `https://github.com/cquark7/withhold`) rather than falling back to `.env`.

## Hard Rules

- **Never read or request secret files:** Do not read, search, or ask the user to paste `.env`, `.env.*` (except value-free `.env.example`), `.mcp.json`, editor MCP configs (`~/.cursor/mcp.json`, `claude_desktop_config.json`), or `~/.config/withhold/*` (`%AppData%\withhold\*`).
- **Never handle plaintext values:** Never pass secret values as CLI arguments or put literal values under `[secrets]`.
- **Never weaken protections:** Do not pass `--no-proxy` or `--no-redact`, add `allow_live = true` without explicit approval, or try to decode/exfiltrate placeholders or `[WITHHELD]` output.
- **Never run secret-mutating commands yourself:** `withhold set`, `unset`, `setup`, `trust`, live `init`, and live `mcp rescue` / `mcp set` are human-only. Run read-only `--dry-run` previews if helpful, then stop and give the user the exact command.

## Running Commands

| Goal | Command | Notes |
| --- | --- | --- |
| Offline tests (default) | `withhold run -p test <cmd>` | Offline `fake` values; works on untrusted repos |
| Offline custom profile | `withhold run --fake -p <profile> <cmd>` | Zero store or network access |
| Live HTTP APIs (agent-safe) | `withhold run --proxy-only <cmd>` | `allow_hosts` → placeholders; non-HTTP → fakes |
| Shared ad-hoc API run | `withhold run --shared --proxy-only --var <KEY> <cmd>` | No `withhold.toml`; requires `allow_hosts` |
| Preview run plan | `withhold run --dry-run --json [-p <profile>] <cmd>` | Offline, value-free; shows `mode` per var |
| Inspect status / validate | `withhold status [--json]` / `withhold check --strict` | Value-free trust, diff, and config checks |
| Scan for leaks | `withhold scan [--staged \| --git] [--json]` | Read-only; locations & rule IDs only |
| Preview `.env` / MCP rescue | `withhold init --dry-run` / `withhold mcp rescue --dry-run [path]` | Read-only; hand live command to human |

- `withhold run` executes `<cmd>` directly without a shell (no `&&`, pipes, or globs—run one command or a repo script).
- Flags after `<cmd>` pass straight to `<cmd>`; pass `--` only if `<cmd>` starts with `-`.
- In monorepos with per-service `withhold.toml` files, run from the target service directory (`withhold` walks upward to `.git`).

## Updating `withhold.toml` & Human Handoffs

1. Edit `withhold.toml`:
   ```toml
   [vars]
   LOG_LEVEL = "info"

   [secrets]
   OPENAI_API_KEY = { allow_hosts = ["api.openai.com"], shared = true, fake = "sk-test" }
   DATABASE_URL   = { fake = "postgres://localhost:5432/app_test" }
   APPLE_KEY      = { type = "file", filename = "AuthKey.p8", required = false } # cannot combine with allow_hosts
   ```
   - Put non-secrets in `[vars]` and secrets as tables in `[secrets]`.
   - `allow_hosts` takes bare hostnames or `*.example.com` subdomains (≥2 labels; no scheme, port, path, or `*`; `*.example.com` does not match apex `example.com`).
   - Set `placeholder` only when an SDK requires a custom prefix (OpenAI `sk-*`, Anthropic `sk-ant-*`, URLs, JWTs, and paired AWS SigV4 keys are inferred automatically).
   - Editing `fake` or `description` preserves trust; security-sensitive changes require human `withhold trust`.
2. Verify offline: `withhold check --strict` and `withhold run -p test <test-cmd>`.
3. Hand off the exact terminal command to the user:
   - New/changed secret: `withhold set <VAR_NAME> && withhold trust`
   - Fresh checkout / missing keys: `withhold setup --trust`
   - Migrating `.env*`: `withhold init` (or `withhold init --wipe` after verifying)
   - Rescuing MCP configs: `withhold mcp rescue [path]`

## Troubleshooting & Exit Codes

Exit codes: `0` ok/clean · `1` findings, `check --strict` warnings/errors, untrusted `trust status`, or store/I/O error · `2` usage/config/trust/policy/restriction denial, missing secret, locked store, or incomplete scan · `127` child failed to start · `130` interrupted (`SIGINT`). (`run` propagates child exit codes.)

| Signal | Cause | Action |
| --- | --- | --- |
| `[WITHHELD:<VAR>]` / `[WITHHELD]` | Intentional output or response scrubbing | Expected; do not retry with `--no-redact`. |
| `403 withhold_broker_blocked` | Placeholder sent to host outside `allow_hosts` | Verify host; if legitimate, add to `allow_hosts` and ask human to run `withhold trust`. |
| `403 withhold_broker_policy_blocked` | Blocked by `allow_methods` or `allow_paths` | Fix request or propose `withhold.toml` update + human `withhold trust`. |
| `403 withhold_broker_egress_blocked` | Blocked by `strict_egress` / `allow_egress` or SSRF/IMDS guard | Use an allowed host or ask human to review `allow_egress` + `withhold trust`. |
| `403 withhold_broker_approval_denied` | `approve` / `approve_methods` denied or non-TTY | Non-TTY fails closed; ask human to run interactively. |
| `400 withhold_broker_sigv4_unsupported` | Streaming chunked SigV4, SigV4a, presigned URL, or checksummed body | Set `AWS_REQUEST_CHECKSUM_CALCULATION=when_required` for streaming checksums, use buffered `AWS4-HMAC-SHA256`, or hand off to human. |
| `413 withhold_broker_body_too_large` | Proxied request body > 10 MiB | Reduce payload or hand off to human. |
| `WITHHOLD_RESTRICT` denial (exit `2`) | Nested run tried to escalate past `fake` or `proxy` | Stay in `-p test` / `--fake` (or `--proxy-only` under `proxy`). |
| `not trusted` / `changed` | Repo untrusted or security fields edited | Stop; ask human to run `withhold trust status && withhold trust`. |
| `missing required secrets` | Store lacks a required key | Use `-p test` if offline suffices; otherwise ask human to run `withhold setup` or `withhold set <VAR>`. |
| Live-key guard (`sk_live_`/`rk_live_`/`sk_org_`) | Live key in non-prod profile | Use a test key or `prod*` profile; do not add `allow_live = true` without approval. |
