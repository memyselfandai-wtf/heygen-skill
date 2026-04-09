---
name: heygen-avatar-fixed
description: |
  Create professional AI avatar videos with HeyGen v2 API. Full control over avatar appearance, voice, script, backgrounds, and multi-scene composition. Uses the correct /v2/video/generate endpoint with proper character and voice structure.
homepage: https://docs.heygen.com
allowed-tools: []
metadata:
  openclaw:
    requires:
      env:
        - HEYGEN_API_KEY
    primaryEnv: HEYGEN_API_KEY
---

# HeyGen Avatar Videos (Fixed)

Generate professional avatar videos with precise control using HeyGen's `/v2/video/generate` API.

## ⚠️ IMPORTANT: Common Mistakes

**WRONG:**
```json
"avatar": {
  "avatar_id": "...",
  "avatar_look_id": "..."
}
```

**CORRECT:**
```json
"character": {
  "type": "avatar",
  "avatar_id": "...",
  "avatar_style": "normal"
}
```

The key differences:
- Use `character` (not `avatar`)
- Include `"type": "avatar"`
- Use `avatar_style` (not `avatar_look_id`)
- `avatar_look_id` is for talking_photo only

## Authentication

All requests require the `X-Api-Key` header:
```bash
curl -X POST "https://api.heygen.com/v2/video/generate" \
  -H "X-Api-Key: $HEYGEN_API_KEY" \
  -H "Content-Type: application/json"
```

## Complete Workflow

### 1. List Available Avatars

```bash
curl -X GET "https://api.heygen.com/v2/avatars" \
  -H "X-Api-Key: $HEYGEN_API_KEY"
```

Response structure:
```json
{
  "data": [
    {
      "avatar_id": "0338a9dd5c0c442f99cb5cab52c9b3c1",
      "name": "Your Avatar Name",
      "preview_image_url": "https://...",
      "default_voice_id": "b270a326d0b54911bc209c2b7539cc73"
    }
  ]
}
```

### 2. List Available Voices

```bash
curl -X GET "https://api.heygen.com/v2/voices" \
  -H "X-Api-Key: $HEYGEN_API_KEY"
```

Response structure:
```json
{
  "data": {
    "voices": [
      {
        "voice_id": "b270a326d0b54911bc209c2b7539cc73",
        "name": "Ben",
        "language": "German",
        "gender": "male",
        "preview_audio": "https://..."
      }
    ]
  }
}
```

### 3. Generate Video (CORRECT STRUCTURE)

```bash
curl -X POST "https://api.heygen.com/v2/video/generate" \
  -H "X-Api-Key: $HEYGEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_inputs": [
      {
        "character": {
          "type": "avatar",
          "avatar_id": "0338a9dd5c0c442f99cb5cab52c9b3c1",
          "avatar_style": "normal"
        },
        "voice": {
          "type": "text",
          "input_text": "Hallo und herzlich willkommen in meinem Labor.",
          "voice_id": "b270a326d0b54911bc209c2b7539cc73"
        },
        "background": {
          "type": "color",
          "color": "#FFFFFF"
        }
      }
    ],
    "dimension": {
      "width": 1920,
      "height": 1080
    }
  }'
```

**Response:**
```json
{
  "data": {
    "video_id": "ebabaf51f329413bbe83b61c37983d97"
  }
}
```

### 4. Poll for Video Status

```bash
curl -X GET "https://api.heygen.com/v2/videos/{video_id}" \
  -H "X-Api-Key: $HEYGEN_API_KEY"
```

**Response (while processing):**
```json
{
  "data": {
    "status": "processing",
    "progress": 45
  }
}
```

**Response (completed):**
```json
{
  "data": {
    "status": "completed",
    "video_url": "https://files2.heygen.ai/...",
    "thumbnail_url": "https://..."
  }
}
```

## Request Body Reference

### Top Level

| Field | Type | Required | Default |
|-------|------|:--------:|---------|
| `video_inputs` | array | ✓ | — |
| `dimension` | object | | `{width: 1920, height: 1080}` |
| `title` | string | | Generated |
| `test` | boolean | | `false` |
| `caption` | boolean | | `false` |

### video_inputs[].character

| Field | Type | Required | Note |
|-------|------|:--------:|------|
| `type` | string | ✓ | `"avatar"` only (not `talking_photo` yet) |
| `avatar_id` | string | ✓ | From `/v2/avatars` endpoint |
| `avatar_style` | string | | `"normal"`, `"closeUp"`, `"circle"` |
| `scale` | number | | 0.5–2.0 (default: 1.0) |
| `offset` | object | | `{x: number, y: number}` |

### video_inputs[].voice

| Field | Type | Required | Note |
|-------|------|:--------:|------|
| `type` | string | ✓ | `"text"` for generated speech |
| `input_text` | string | ✓ | Avatar's script (max 5000 chars) |
| `voice_id` | string | ✓ | From `/v2/voices` endpoint |

### video_inputs[].background

| Field | Type | Required | Default |
|-------|------|:--------:|---------|
| `type` | string | ✓ | `"color"` |
| `color` | string | ✓ if type=color | Hex color, e.g., `"#FFFFFF"` |

Examples:
```json
{
  "background": {
    "type": "color",
    "color": "#FFFFFF"  // White background
  }
}
```

## Test Mode

Generate videos without consuming credits (watermarked):

```json
{
  "video_inputs": [...],
  "test": true
}
```

## Avatar Styles

| Style | Effect |
|-------|--------|
| `"normal"` | Standard full-body avatar |
| `"closeUp"` | Head and shoulders close-up |
| `"circle"` | Avatar in a circular frame |

## Multi-Scene Videos

Include multiple objects in `video_inputs` array:

```json
{
  "video_inputs": [
    {
      "character": { "type": "avatar", "avatar_id": "..." },
      "voice": { "type": "text", "input_text": "Scene 1", "voice_id": "..." },
      "background": { "type": "color", "color": "#FFFFFF" }
    },
    {
      "character": { "type": "avatar", "avatar_id": "..." },
      "voice": { "type": "text", "input_text": "Scene 2", "voice_id": "..." },
      "background": { "type": "color", "color": "#F0F0F0" }
    }
  ]
}
```

## Status Polling

Poll `/v2/videos/{video_id}` until status is `completed`:

```python
import requests
import time

api_key = "your_key"
video_id = "ebabaf51f329413bbe83b61c37983d97"

for i in range(60):  # Max 5 minutes
    response = requests.get(
        f"https://api.heygen.com/v2/videos/{video_id}",
        headers={"X-Api-Key": api_key}
    )
    data = response.json()["data"]
    status = data["status"]
    
    if status == "completed":
        print(f"✅ Video ready: {data['video_url']}")
        break
    elif status == "failed":
        print(f"❌ Video failed: {data.get('error')}")
        break
    else:
        print(f"⏳ Processing... {data.get('progress', 0)}%")
    
    time.sleep(5)
```

## Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `"character is invalid"` | Using `avatar` instead of `character` | Change to `"character": {"type": "avatar", ...}` |
| `"avatar_id not found"` | Invalid avatar ID | List avatars with `/v2/avatars` endpoint |
| `"voice_id not found"` | Invalid voice ID | List voices with `/v2/voices` endpoint |
| `"MissingKeyPair"` | Signed URL expired (test mode) | Regenerate in production mode |

## Best Practices

✅ Always validate avatar_id and voice_id before generating
✅ Use test mode for development
✅ Poll with 5-10 second intervals (don't spam)
✅ Set generous timeout (videos take 5-15 minutes)
✅ Include proper error handling for failed videos
✅ Store video URLs immediately (they expire)

## References

- HeyGen API Docs: https://docs.heygen.com/reference
- Avatar List: https://docs.heygen.com/reference/list-avatars
- Voice List: https://docs.heygen.com/reference/list-voices
- Video Generation: https://docs.heygen.com/reference/create-an-avatar-video-v2
