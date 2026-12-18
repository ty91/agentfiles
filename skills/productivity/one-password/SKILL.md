---
name: one-password
description: "Use the 1Password CLI (op) safely for API keys, tokens, passwords, and credentials. Load before any op command to avoid macOS dialog spam."
---

# 1Password CLI

Stable binary lives at `~/.local/bin/op` — never install or upgrade via Homebrew cask (Caskroom path churn re-triggers macOS App Data dialogs). See `references/cli-examples.md` for read/run/inject/write snippets, JSON field extraction, vault admin limits, and upgrade steps.

## Access paths (strict order)

**1. Service account — default, zero prompts.** `OP_SERVICE_ACCOUNT_TOKEN` lives in `~/.config/op/agents-service-account-token` (mode `0600`) and is exported via `~/.profile` (sourced by `~/.zprofile`) and `~/.zshenv`, scoped to the `agents` vault (read+write).

- Always set `OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false`, pass `--vault agents`, and append `</dev/null`:
  `OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false op item get "<item>" --vault agents ... </dev/null`
- NEVER pass `--account` or run `op signin` on this path (routes through the desktop app, or silently scopes to service-account vaults while the token is set).
- Missing/expired token or failed read: report the exact error and ask. Never silently fall back to the desktop app.
- Health check: `OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false op whoami </dev/null >/dev/null 2>&1; echo op_rc:$?`

**2. Desktop app — explicit consent only.** For items genuinely outside `agents` (the `Personal` vault).

- STOP and ask in chat first (item name + why needed). Wait for yes.
- After consent, `unset OP_SERVICE_ACCOUNT_TOKEN` in the SAME shell/command, then use `--account my.1password.com` (account email is `ty91kr@gmail.com`, no dot). No `op signin` is needed while the 1Password app is unlocked.
- Run consented Path-2 commands inside a dedicated tmux server (`${TMPDIR:-/tmp}/op-work-tmux/op-work.sock`, session `op-work`, permanent keeper window `shell`, one disposable task window per task) rather than Rex or ad-hoc shells so Touch ID approval is reused across the task; kill the task window when done.
- When running on `mini` (headless), check `air` online state via `tailscale status --json` and route Path-2 over non-interactive SSH to `air`. If `air` is offline or unreachable over SSH, report it and stop rather than firing an invisible prompt on `mini`.

## Guardrails

- When an item title is unknown, run a vault-scoped metadata-only search in `agents` (titles/IDs only) before asking for Path-2 consent.
- Never print or paste secrets into logs, chat, or code; validate by shape only (length/prefix/newlines) and prefer `op run` / `op inject` over writing secrets to disk.
- For items with multiple concealed fields, do not rely on `--field` / `--fields label=` (known to silently return the wrong concealed field); extract the exact label from `--format json` (see `references/cli-examples.md`).
- New secrets default to `agents` via Path 1 (Personal writes only on explicit ask). Use lowercase kebab-case (`service-purpose[-project][-environment]`) and case-sensitive category `"API Credential"`.
- Never put unguarded `eval "$(op completion zsh)"` in rc files. If macOS App Data dialogs repeat, stop retrying, verify both Path-1 overrides are set, and run `pkill -f 'op daemon'` only when no `op` task is active.
