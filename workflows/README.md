# Gmail Daily Digest to Discord

`gmail-daily-digest.json` polls multiple Gmail accounts once a day, drops mail matching a blacklist (or keeps only whitelisted senders if any are defined), tags + summarizes the rest with OpenAI, and posts one aggregated digest to Discord.

## Import

1. In the n8n editor: **Workflows → Import from File** → select `gmail-daily-digest.json`.
2. The workflow ships with 2 example Gmail account nodes (`Gmail - Account 1`, `Gmail - Account 2`). To add more accounts, duplicate a `Gmail` node + its following `Set` node (bump `accountIndex`), and add another input to `Merge All Accounts`.

## Data Tables to create

Create these under **Data Tables** in n8n before running the workflow.

**`email_rules`** — whitelist/blacklist:

| pattern | list_type |
|---|---|
| `*@spam-domain.com` | `blacklist` |
| `*@important-client.com` | `whitelist` |

- If `email_rules` has zero `whitelist` rows, every non-blacklisted sender is kept.
- If it has any `whitelist` rows, only matching senders are kept (blacklist is still checked first).
- `pattern` supports an exact address (`someone@example.com`) or a domain wildcard (`*@example.com`).

**`email_tags`** — the tag set the AI classifies into:

| tag_name | description | discord_color |
|---|---|---|
| `Finance` | invoices, payments, billing | `#57F287` |
| `Work` | client/project communication | `#5865F2` |
| `Security` | OTPs, login alerts, password resets | `#ED4245` |
| `Newsletter` | subscriptions, marketing | `#FEE75C` |

Add/remove rows to change the categories — the AI prompt reads this table each run, no workflow edit needed.

## Credentials to configure

- One **Gmail OAuth2** credential per account, mapped onto each `Gmail - Account N` node.
- One **OpenAI API** credential on the `Classify + Summarize (OpenAI)` node.
- One **Discord Webhook** credential on `Send Digest to Discord` (create a webhook in the target Discord channel's settings → Integrations → Webhooks).

## Schedule

`Daily Trigger` defaults to `0 7 * * *` (7 AM, using this repo's `TIMEZONE`/`GENERIC_TIMEZONE`). Edit the cron expression in that node to change it.

## Notes / things to verify on import

- Node type versions (`typeVersion`) were authored against a recent n8n release; if your instance flags a node as outdated, open it and let n8n auto-upgrade the version.
- The `Data Table` node requires a recent n8n version with the native Data Tables feature enabled.
- Gmail's API doesn't return which of your accounts a message belongs to — that's why each account's `Set` node stamps `account`/`accountIndex`, used later to build the correct `mail.google.com/mail/u/<index>/...` link.
- Discord message content is capped at ~2000 characters; `Build Discord Message` chunks the digest into multiple messages if needed.
