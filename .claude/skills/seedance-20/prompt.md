# Seedance 2.0 — Video Generation Skill

Generate videos with **Seedance 2.0** (ByteDance), a reference-driven model that supports consistent identity, multi-SKU product shots, image/video/audio references, start-frame and end-frame control.

## Model ID
`seedance_2_0`

## Capabilities
- Text-to-video and image-to-video generation
- Consistent character/product identity across shots
- Start-frame and end-frame pinning
- Audio reference input (drives pacing/mood)
- Video reference input (motion/style transfer)
- Duration: 4–15 seconds
- Aspect ratios: `auto` `21:9` `16:9` `4:3` `1:1` `3:4` `9:16`

## Parameters
| param | default | options |
|---|---|---|
| `resolution` | `720p` | `480p` `720p` `1080p` |
| `mode` | `std` | `std` (quality) · `fast` (cheaper, no 1080p) |
| `bitrate_mode` | `standard` | `standard` · `high` |
| `genre` | `auto` | `auto` `action` `horror` `comedy` `noir` `drama` `epic` |

> `generate_audio` is **not** supported. For audio, pass an audio file via `medias` with `role: audio`.

## Media Roles
| role | use |
|---|---|
| `image` | General reference image (identity/style) |
| `start_image` | Pin the first frame exactly |
| `end_image` | Pin the last frame exactly |
| `video` | Video reference (motion/style transfer) |
| `audio` | Audio reference (pacing/mood driver) |

## Step-by-Step Usage

### 1. Handle media inputs
- **Local file (Apps UI):** call `media_upload_widget` — do NOT ask for Claude chat attachment
- **Web URL:** call `media_import_url` first, then pass the returned `media_id` — never pass raw URLs in `medias[].value`
- **No reference:** skip media steps entirely

### 2. Generate
Call `generate_video` with `params.model: "seedance_2_0"`.

```json
{
  "params": {
    "model": "seedance_2_0",
    "prompt": "...",
    "aspect_ratio": "16:9",
    "duration": 5,
    "resolution": "720p",
    "mode": "std",
    "genre": "auto",
    "medias": [
      { "value": "<media_id>", "role": "start_image" }
    ]
  }
}
```

### 3. Check cost first (optional)
Add `"get_cost": true` to preflight credit cost before committing.

### 4. Recovery
If `generate_video` returns a `recovery_tool`, call it immediately — do not ask the user first.

## Common Recipes

**Text-to-video (no reference):**
Prompt + desired `aspect_ratio`, `duration`, `genre`. Omit `medias`.

**Image-to-video (identity consistent):**
Import or upload the reference image → pass `media_id` with `role: "image"`.

**Bookend control (start + end frames):**
Upload/import two images → pass one as `role: "start_image"`, other as `role: "end_image"`.

**Audio-driven video:**
Import audio file → pass `media_id` with `role: "audio"`. Do NOT set `generate_audio`.

**Motion transfer from existing video:**
Import source video → pass `media_id` with `role: "video"`.

## Tips
- For cinematic product/e-commerce shots, pair a `role: "image"` reference with a descriptive prompt.
- `fast` mode is good for drafts; use `std` for final output.
- `high` bitrate mode is recommended for 1080p deliverables.
- `genre` nudges lighting and editing style; `auto` works well for most prompts.
- Up to 4 results per call (`count: 1–4`).
