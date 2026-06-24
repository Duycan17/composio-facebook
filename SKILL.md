---
name: composio-facebook
description: Post to Facebook Pages via Composio (Python SDK, CLI, MCP). Covers auth, FACEBOOK_LIST_MANAGED_PAGES, text/photo/video posts, draft publish, and troubleshooting. Use when the user mentions Composio + Facebook, Page posts, fanpage automation, Facebook video upload, or Stories of Hope-style publishing.
---

# Composio Facebook (Page posting)

Docs: https://docs.composio.dev/toolkits/facebook

Composio exposes Facebook **Page** tools (not personal profile posting). Requires `pages_manage_posts` and manage-level Page access.

## When to use

- List Pages the user manages
- Create text, photo, or video posts on a Page
- Upload drafts and publish later
- Debug why a post is missing from Content Library
- Wire Composio Facebook into an app or MCP server

For generic Composio CLI (`composio execute`, `composio link`), use the `composio-cli` skill instead.

## Security

- Never commit or paste `COMPOSIO_API_KEY`, auth config ids (`ac_...`), or Facebook `access_token` values from API responses.
- Examples use placeholders (`YOUR_PAGE_ID`, `api_key="..."`). Load secrets from environment only.

## Prerequisites

| Variable | Purpose |
|----------|---------|
| `COMPOSIO_API_KEY` | From https://platform.composio.dev (or `composio login`) |
| `COMPOSIO_FACEBOOK_AUTH_CONFIG_ID` | Auth config ID (`ac_...`) for toolkit `facebook` |
| `FACEBOOK_COMPOSIO_USER_ID` | Stable end-user id for connected accounts (default: `default`) |
| `COMPOSIO_FACEBOOK_TOOLKIT_VERSION` | Pin toolkit version (e.g. `20260616_00`) to avoid `ToolVersionRequiredError` |

Optional: `COMPOSIO_FACEBOOK_MCP_SERVER_ID` after creating an MCP server.

## Auth workflow

1. Create a **Facebook** auth config in the Composio dashboard.
2. Generate a connect link and complete OAuth in the browser:

```python
from composio import Composio

composio = Composio(api_key="...")
link = composio.connected_accounts.link(
    user_id="default",
    auth_config_id="ac_...",
)
print(link.redirect_url)
connected = link.wait_for_connection()
```

CLI equivalent: `composio link facebook`

3. Confirm connection: `FACEBOOK_LIST_MANAGED_PAGES` returns Page ids and names.

**Identity verification:** Facebook may block live Page posts until the user verifies identity in the **Facebook mobile app**. Symptom: Vietnamese/English error about confirming identity before posting as the Page. Draft uploads (`published: false`) may still work.

## Python SDK pattern

```python
from composio import Composio

composio = Composio(
    api_key="...",
    toolkit_versions={"facebook": "20260616_00"},
    dangerously_allow_auto_upload_download_files=True,  # required for local video/file upload
)

result = composio.tools.execute(
    "FACEBOOK_CREATE_VIDEO_POST",
    {
        "page_id": "YOUR_PAGE_ID",
        "video": "/path/to/video.mp4",  # local path OK with flag above
        "title": "Post title",
        "description": "Caption (keep moderate length)",
        "published": True,
    },
    user_id="default",
)

if not result.get("successful"):
    raise RuntimeError(result.get("error"))
```

Pin toolkit versions at SDK init — do not rely on implicit latest. See [reference.md](reference.md) for tool slugs and parameters.

## Core workflows

### 1. List managed Pages

```
FACEBOOK_LIST_MANAGED_PAGES  →  data[].id, data[].name, data[].tasks
```

Use numeric `id` as `page_id`. User must have `CREATE_CONTENT` / `MANAGE` in `tasks`.

### 2. Text post

`FACEBOOK_CREATE_POST`: `page_id`, `message`, optional `link`, `published` (default `true`).

### 3. Photo post

`FACEBOOK_CREATE_PHOTO_POST`: `page_id`, `url` (public image URL), optional `caption`, `published`.

### 4. Video post (Reel-style Page video)

`FACEBOOK_CREATE_VIDEO_POST`: `page_id`, **`video` OR `file_url`** (one required), optional `title`, `description`, `published`, `targeting`, `scheduled_publish_time`.

- `published: true` → live on Page feed (public when published)
- `published: false` → draft / unpublished (not in Content Library **Published** filter)
- `scheduled_publish_time` requires `published: false` (Unix UTC, ≥10 min future)
- MP4 with H.264 + AAC recommended

**No `privacy` field** on video posts. Page content is public (`EVERYONE`) when published. Users cannot set “Friends only” on Page posts via this API.

### 5. Draft → publish

If upload used `published: false`:

```
FACEBOOK_PUBLISH_SCHEDULED_POST
  post_id: <video_id>      # bare id, e.g. "987654321012345"
  page_id: <page_id>      # required — compound "pageId_postId" often fails
```

Then verify with `FACEBOOK_GET_POST` using **compound** id `pageId_postId` and field `is_published`.

`FACEBOOK_GET_SCHEDULED_POSTS` may return **empty** for API-uploaded videos; check `FACEBOOK_GET_PAGE_POSTS` or `FACEBOOK_GET_PAGE_VIDEOS` instead.

### 6. Verify post status

```
FACEBOOK_GET_POST
  post_id: "pageId_postId"   # NOT bare video id
  fields: "id,is_published,privacy,permalink_url,message,created_time"
```

| Symptom | Likely cause |
|---------|----------------|
| Not in **Published** tab | `is_published: false` (draft) |
| Privacy shows Public but still hidden | Still unpublished — check `is_published` |
| `publish` returns success but still draft | Identity verification not complete |
| 500 “reduce the amount of data” | Shorten `description` / caption and retry |
| Local file upload fails | Enable `dangerously_allow_auto_upload_download_files=True` |

### 7. List recent Page posts

```
FACEBOOK_GET_PAGE_POSTS
  page_id, limit (max 100)
  fields: "id,message,is_published,permalink_url,created_time,attachments"
```

Post id format in feed: `pageId_postId`. Reel URL often in `attachments.data[].target.url`.

## MCP server (Cursor / agents)

```python
server = composio.mcp.create(
    name="facebook-page-poster",
    toolkits=[{"toolkit": "facebook", "auth_config_id": "ac_..."}],
    allowed_tools=[
        "FACEBOOK_LIST_MANAGED_PAGES",
        "FACEBOOK_CREATE_POST",
        "FACEBOOK_CREATE_PHOTO_POST",
        "FACEBOOK_CREATE_VIDEO_POST",
        "FACEBOOK_GET_POST",
        "FACEBOOK_GET_PAGE_POSTS",
        "FACEBOOK_PUBLISH_SCHEDULED_POST",
        "FACEBOOK_GET_SCHEDULED_POSTS",
        "FACEBOOK_GET_PAGE_VIDEOS",
    ],
)
instance = composio.mcp.generate("default", server.id)
# instance["url"] → add to Cursor MCP config
```

Persist `server.id` as `COMPOSIO_FACEBOOK_MCP_SERVER_ID`.

## CLI quick reference

```bash
composio link facebook
composio execute FACEBOOK_LIST_MANAGED_PAGES -d '{}'
composio execute FACEBOOK_CREATE_VIDEO_POST --get-schema
composio execute FACEBOOK_CREATE_VIDEO_POST --file ./reel.mp4 -d \
  '{ "page_id": "...", "title": "...", "description": "...", "published": true }'
```

## Agent checklist

Copy when doing a Page post end-to-end:

```
- [ ] COMPOSIO_API_KEY and COMPOSIO_FACEBOOK_AUTH_CONFIG_ID set
- [ ] FACEBOOK_LIST_MANAGED_PAGES → confirm page_id
- [ ] Choose tool: CREATE_POST | CREATE_PHOTO_POST | CREATE_VIDEO_POST
- [ ] For local video: dangerously_allow_auto_upload_download_files=True
- [ ] published: true for live, false for draft
- [ ] FACEBOOK_GET_POST → is_published and permalink_url
- [ ] If draft: FACEBOOK_PUBLISH_SCHEDULED_POST (video id + page_id)
```

## Pricing note

Composio free tier: **20,000 tool calls/month** ($0). Each `execute` counts as one call. https://composio.dev/pricing

## Additional resources

- Tool parameters and edge cases: [reference.md](reference.md)
- Toolkit index: https://docs.composio.dev/toolkits/facebook
- Connected accounts: https://docs.composio.dev/docs/auth-configuration/connected-accounts
