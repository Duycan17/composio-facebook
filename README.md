# composio-facebook

Cursor Agent Skill for posting to **Facebook Pages** via [Composio](https://composio.dev).

## Install

Copy into your Cursor skills directory:

```bash
git clone https://github.com/Duycan17/composio-facebook.git ~/.cursor/skills/composio-facebook
```

Or clone into `~/.agents/skills/composio-facebook` if you use that path.

## Usage

Attach the skill in Cursor or mention **composio-facebook** when you want to:

- Connect Facebook via Composio
- List managed Pages
- Post text, photos, or videos
- Publish drafts and verify `is_published` status

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main agent instructions |
| `reference.md` | Tool slugs, parameters, error table |

## Requirements

- [Composio](https://platform.composio.dev) account (free tier: 20k tool calls/mo)
- Facebook Page with `pages_manage_posts` permission
- Env vars only — **never commit** `COMPOSIO_API_KEY`, auth config ids, or tokens to git

Set in `.env` (gitignored) or your shell:

- `COMPOSIO_API_KEY`
- `COMPOSIO_FACEBOOK_AUTH_CONFIG_ID`

## Security

- **Never** put API keys, OAuth tokens, or `access_token` values from API responses in skills, README, or commits.
- Use placeholders in examples (`YOUR_PAGE_ID`, `api_key="..."`).
- Page ids and public post urls in examples are fine; secrets are not.

## Docs

- Composio Facebook toolkit: https://docs.composio.dev/toolkits/facebook
- Composio pricing: https://composio.dev/pricing

## License

MIT
