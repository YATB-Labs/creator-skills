# Apify video intake (TikTok / Instagram)

Use this when a TikTok or Instagram link cannot be downloaded directly (in-app browser / `yt-dlp` blocked) and the user has an Apify API token or Apify MCP.

Captions rarely contain the spoken script. After you have an MP4, transcribe it locally (or via the user's preferred STT API). Optionally inspect the first 3–5 seconds for on-screen text hooks.

## URL normalization and redirect resolution

Resolve short/share links **before** calling Apify. `HEAD` with `redirect: "manual"`, up to 5 hops, browser `User-Agent`.

**TikTok**

- `vm.tiktok.com`, `vt.tiktok.com`, `tiktok.com/t/<id>` → `https://www.tiktok.com/@.../video/<id>` (or `/photo/<id>`).

**Instagram**

- `instagram.com/share/...`, `l.instagram.com/?u=...` → `https://www.instagram.com/p/<shortCode>/` or `/reel/<shortCode>/`.
- **Gotcha:** Rewrite `/reel/<shortCode>/` or `/reels/<shortCode>/` → `/p/<shortCode>/` before calling Apify. The Instagram actor scrapes `/p/` much more reliably than `/reel/`.

## Actors and inputs

### TikTok

- Actor: `clockworks/free-tiktok-scraper` (ID: `OtzYfK1ndEGdwWFKQ`)
- Profile-level recent posts: `clockworks/tiktok-profile-scraper`

Input:

```json
{
  "postURLs": ["https://www.tiktok.com/@.../video/<id>"],
  "resultsPerPage": 1,
  "shouldDownloadVideos": true,
  "shouldDownloadCovers": true,
  "shouldDownloadSlideshowImages": true,
  "shouldDownloadSubtitles": false
}
```

`shouldDownloadVideos: true` is required for a reliable Apify-hosted MP4 (`mediaUrls[0]`). Direct TikTok CDN links often 403 or expire. Native subtitles (`shouldDownloadSubtitles: true`) are often missing, so transcribing the MP4 is more reliable.

### Instagram

- Actor: `apify/instagram-scraper` (ID: `shu8hvrXbJbY3Eb9W`)
- Profile-level recent reels: `apify/instagram-reel-scraper`

Input (use `/p/` URLs):

```json
{
  "directUrls": ["https://www.instagram.com/p/<shortCode>/"],
  "resultsLimit": 1
}
```

## Key output fields (default dataset)

**TikTok**

- `mediaUrls[0]` — Apify-hosted MP4
- `isSlideshow` + `slideshowImageLinks[].downloadLink`
- `videoMeta.{coverUrl,width,height,duration}`
- `text` — caption
- `authorMeta.name`
- `playCount`, `diggCount`, `commentCount`, `shareCount`, `collectCount`

**Instagram**

- `type` — `"Video"` | `"Sidecar"` | `"Image"`
- `videoUrl` — direct CDN MP4 (download immediately; signed URLs expire quickly)
- `displayUrl`
- `images[]` — when `"Sidecar"`
- `caption`
- `ownerUsername`, `shortCode`
- `videoDuration`
- `videoPlayCount ?? videoViewCount`
- `likesCount`, `commentsCount`

No transcript is returned. Transcribe the downloaded MP4.

## API flow

REST:

1. `POST https://api.apify.com/v2/acts/<actorId>/runs` with `Authorization: Bearer $APIFY_API_TOKEN`
2. Poll `GET /v2/actor-runs/<runId>` until `SUCCEEDED`
3. `GET /v2/datasets/<defaultDatasetId>/items?limit=1`

Or Apify MCP: `call-actor` then `get-actor-output`.

## Gotchas

- Download Instagram `videoUrl` immediately (signed CDN URLs expire quickly).
- HTTP 200 `SUCCEEDED` can still fail the post: check `item.error` (`"restricted_page"`, `"Post is sensitive content."`, `"Post not found or private."`).
- Handle carousels/slideshows without failing on a missing video URL: TikTok `isSlideshow`, Instagram `type === "Sidecar"`.
- Captions are not the spoken script: download the MP4, transcribe, optionally inspect the first 3–5 seconds for on-screen text hooks.
