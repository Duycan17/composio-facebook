# Composio Facebook — tool reference

Source: https://docs.composio.dev/toolkits/facebook

## Primary posting tools

### FACEBOOK_LIST_MANAGED_PAGES

Returns Pages the authenticated user can manage.

| Param | Required | Notes |
|-------|----------|-------|
| (none) | | Returns `id`, `name`, `category`, `tasks`, `access_token` (do not log tokens) |

### FACEBOOK_CREATE_POST

| Param | Required | Notes |
|-------|----------|-------|
| `page_id` | Yes | Numeric Page id |
| `message` | | Post text |
| `link` | | Optional URL preview |
| `published` | | Default `true` |
| `scheduled_publish_time` | | Requires `published: false` |

### FACEBOOK_CREATE_PHOTO_POST

| Param | Required | Notes |
|-------|----------|-------|
| `page_id` | Yes | |
| `url` | Yes | Publicly accessible image URL |
| `caption` | | |
| `published` | | Default `true` |

### FACEBOOK_CREATE_VIDEO_POST

Creates a video on a Facebook Page. Requires `pages_manage_posts`.

| Param | Required | Notes |
|-------|----------|-------|
| `page_id` | Yes | Page id, not profile id |
| `video` | One of | Local file (`file_uploadable`); use SDK auto-upload flag |
| `file_url` | One of | Direct MP4 URL (not watch/share page URL) |
| `title` | | |
| `description` | | Caption; very long text may trigger FB 500 errors |
| `published` | | Default `true`; `false` = draft |
| `targeting` | | Optional audience targeting object |
| `scheduled_publish_time` | | Unix UTC; only with `published: false` |

**Output:** `data.id` = video id (use for publish-draft flow).

**Not supported:** dedicated Reels API (`video_reels` upload session). This tool creates a **Page video post** (often surfaces as `/reel/` URL).

## Read / publish tools

### FACEBOOK_GET_POST

| Param | Required | Notes |
|-------|----------|-------|
| `post_id` | Yes | Format **`pageId_postId`** (e.g. `123456789012345_987654321012345`) |
| `fields` | | e.g. `id,message,is_published,privacy,permalink_url,created_time,attachments` |

Bare video ids are **invalid** for this tool.

### FACEBOOK_GET_PAGE_POSTS

| Param | Required | Notes |
|-------|----------|-------|
| `page_id` | Yes | |
| `limit` | | Max 100 |
| `fields` | | Default includes `id,message,created_time,permalink_url,attachments` |
| `since` / `until` | | Time filters |

Useful fields: `is_published`, `permalink_url`.

### FACEBOOK_GET_PAGE_VIDEOS

| Param | Required | Notes |
|-------|----------|-------|
| `page_id` | Yes | |
| `limit` | | Max 100; paginate with cursors |
| `fields` | | Include `published`, `description`, `permalink_url` if available |
| `type` | | `uploaded` or `tagged` |

### FACEBOOK_GET_SCHEDULED_POSTS

Unpublished/scheduled **posts** for a Page. May be empty when content exists only as unpublished **videos** from `CREATE_VIDEO_POST`.

### FACEBOOK_PUBLISH_SCHEDULED_POST

Publishes draft/scheduled content (`is_published` → true).

| Param | Required | Notes |
|-------|----------|-------|
| `post_id` | Yes | Use **bare video/post id** + `page_id` |
| `page_id` | Recommended | Compound `pageId_postId` often returns error subcode `1664001` |

### FACEBOOK_UPDATE_POST

Updates **text** on an existing post (`post_id`, `message`). Does not publish drafts.

## ID formats (common mistakes)

| Context | Format | Example |
|---------|--------|---------|
| `page_id` | Numeric string | `123456789012345` |
| `FACEBOOK_GET_POST` | `pageId_postId` | `123456789012345_987654321012345` |
| `FACEBOOK_PUBLISH_SCHEDULED_POST` | Bare id + `page_id` | `post_id: "987654321012345"` |
| Video reel URL | | `https://www.facebook.com/reel/{video_id}/` |

## Privacy vs published

- **`privacy.value`**: `EVERYONE` = Public (typical for Page posts)
- **`is_published`**: `false` = draft (hidden from Published filter in Meta Business Suite)
- Changing privacy in the UI is often impossible because Page posts are already public; the real gate is **publish state** and **identity verification**.

## SDK initialization (recommended)

```python
from composio import Composio

composio = Composio(
    api_key=os.environ["COMPOSIO_API_KEY"],
    toolkit_versions={"facebook": os.environ.get("COMPOSIO_FACEBOOK_TOOLKIT_VERSION", "20260616_00")},
    dangerously_allow_auto_upload_download_files=True,
)
```

## Errors

| Error | Action |
|-------|--------|
| `ToolVersionRequiredError` | Set `toolkit_versions={"facebook": "YYYYMMDD_NN"}` |
| Identity verification (400) | User completes verification in Facebook mobile app |
| `FileUploadable` / path rejected | Enable auto upload flag; file under `~/.composio/temp` |
| `reduce the amount of data` (500) | Shorten description; retry |
| `Invalid post_id format` | Use compound id for GET_POST; bare id for PUBLISH_SCHEDULED_POST |
| `subcode: 1664001` on publish | Pass bare video id with `page_id`, not compound id |

## Related Composio docs

- Executing tools: https://docs.composio.dev/docs/tools-direct/executing-tools
- Toolkit versioning: https://docs.composio.dev/docs/tools-direct/toolkit-versioning
- MCP create: https://docs.composio.dev/docs/single-toolkit-mcp
- File upload protection: https://docs.composio.dev/docs/changelog/2025/11/10
