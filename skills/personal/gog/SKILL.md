---
name: gog
description: Use the gog CLI for Google Workspace tasks including Gmail, Google Calendar, Drive, Docs, Sheets, and Slides.
---

# gog CLI

Use `gog` for Google account tasks (Gmail, Calendar, Drive, Docs, Sheets, Slides). Run `gog <command> --help` for subcommand flags and prefer `--json` or `--plain` for scriptable output.

- Default account: `ty91.kr@gmail.com`
- Enabled APIs (GCP project `my-gog-project-504608`, OAuth client `gogcli`): Gmail, Calendar, Drive, Docs, Sheets, Slides.
- Safety: use `--readonly` for read-only inspection and `--gmail-no-send` when sending email is not explicitly requested. Do not send email or mutate/delete Calendar or Drive items without user confirmation.

## Setup & 1Password Backup

If `gog auth credentials list --no-input` shows no stored credentials on a machine, restore the Desktop OAuth client JSON from 1Password:

- Follow the `one-password` skill first (`~/.agents/skills/one-password/SKILL.md`).
- Vault / item: `agents` / `google-oauth-gogcli` (attachment: `credentials_json`; fields: `client_id`, `client_secret`, `project_id`, `account`, `client_name`).

```sh
OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false \
  ~/.local/bin/op read --out-file /tmp/gog-client-secret.json \
  "op://agents/google-oauth-gogcli/credentials_json" </dev/null
gog auth credentials set /tmp/gog-client-secret.json --no-input
rm -f /tmp/gog-client-secret.json
```

Then authorize the account and verify:

```sh
gog auth add ty91.kr@gmail.com --services gmail,calendar,drive,docs,sheets,slides
gog auth doctor --check
```
