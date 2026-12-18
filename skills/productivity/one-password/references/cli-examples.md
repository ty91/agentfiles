# op CLI examples

## Read

- `op read op://agents/vread-supabase/database\ password`
- `op read "op://agents/Cloudflare R2 (Wrangler)/api token"`
- `op read --out-file ./key.pem "op://agents/<item>/<file field>"`

## Run / Inject (preferred over writing secrets to disk)

- `export DB_PASSWORD="op://agents/vread-supabase/database password"`
- `op run --no-masking -- printenv DB_PASSWORD`
- `op run --env-file="./.env" -- <command>`
- `echo "db_password: {{ op://agents/vread-supabase/database password }}" | op inject`
- `op inject -i config.yml.tpl -o config.yml`

All of these follow the path-1 rules: prefix with the two override variables and append `</dev/null`.

## Whoami / accounts

- `op whoami` — with the service token exported, reports `SERVICE_ACCOUNT`.
- `op account list` — desktop-integrated accounts; shows `my.1password.com` / `ty91kr@gmail.com`.

## Account routing

- Default path: service account (`OP_SERVICE_ACCOUNT_TOKEN` from `~/.config/op/agents-service-account-token` via `~/.profile` / `~/.zshenv` + `--vault agents`). No `--account`, no `op signin` — either forces the desktop-app path.
- The exported token silently overrides `--account`; before any personal-account command, `unset OP_SERVICE_ACCOUNT_TOKEN` in that same shell.
- Personal reads: `--account my.1password.com` only in a consented desktop flow. Account email is `ty91kr@gmail.com` (no dot).

## Item create/edit without printing secrets

`op item create` category values are the human-readable name. For API tokens, use `"API Credential"` (case-sensitive).

Default (service account, agents vault, no prompts):

```bash
ITEM_TITLE="Service API Tokens"
FIELD_NAME="api_token"
TOKEN="$(pbpaste)"
OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false \
  op item create --vault agents --category "API Credential" \
  --title "$ITEM_TITLE" "$FIELD_NAME[password]=$TOKEN" >/dev/null </dev/null
OP_LOAD_DESKTOP_APP_SETTINGS=false OP_BIOMETRIC_UNLOCK_ENABLED=false \
  op item get "$ITEM_TITLE" --vault agents --format json </dev/null >/dev/null && echo stored
```

Personal account (explicit ask only, consented desktop flow):

```bash
unset OP_SERVICE_ACCOUNT_TOKEN
op item edit "$ITEM_TITLE" --account my.1password.com "$FIELD_NAME[password]=$TOKEN" >/dev/null
```

## Exact JSON field read (multiple concealed fields)

`op --field NAME` and `--fields label=NAME` can silently return the wrong concealed field when an item has multiple concealed fields. For CI, config, or multi-secret items, extract the exact label from JSON and validate shape only:

```bash
value="$(
  OP_LOAD_DESKTOP_APP_SETTINGS=false \
    OP_BIOMETRIC_UNLOCK_ENABLED=false \
    op item get "<item title>" --vault agents --format json </dev/null |
    FIELD_LABEL="<label>" node -e 'let s="";process.stdin.on("data",d=>s+=d);process.stdin.on("end",()=>{const f=(JSON.parse(s).fields||[]).find(x=>x.label===process.env.FIELD_LABEL);if(!f?.value)process.exit(2);process.stdout.write(f.value);})'
)"
echo "field_len:${#value}"
echo "field_has_newline:$(printf %s "$value" | wc -l | tr -d ' ')"
```

## Vault administration (service account limits)

- Create vault: `op vault create <name>` — works.
- Grant a person access to a service-created vault:
  `op vault user grant --vault <name> --user <user-id> --permissions allow_viewing,allow_editing,allow_managing` — works.
- Delete a person-created vault: fails with 403; delete from the 1Password app/web instead.
- `op item move --current-vault <a> --destination-vault <b>` re-creates the item with a new ID; update any `op://` references afterward.

## Upgrading `op` at the stable path

1. Download the official signed pkg from https://app-updates.agilebits.com/product_history/CLI2.
2. Verify signature with `pkgutil --check-signature <pkg>` (Developer ID Installer: AgileBits Inc. `2BUA8C4S2C`, Apple-notarized).
3. Extract and install without double-clicking (the GUI installer targets `/usr/local/bin`):
   `pkgutil --expand-full <pkg> <dir> && install -m 755 <dir>/op.pkg/Payload/op ~/.local/bin/op`
4. Re-run the prompt-free `whoami` check.

## References

- Official docs: https://developer.1password.com/docs/cli/get-started/
- App-integration toggle: https://developer.1password.com/docs/cli/app-integration/
- Known repeated-dialog bug: https://github.com/1Password/shell-plugins/issues/586
- Upstream inspiration: https://github.com/steipete/agent-scripts (`skills/one-password`)
