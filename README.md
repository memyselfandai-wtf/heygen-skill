# HeyGen Avatar Video Skill

Generate professional AI avatar videos with precise control using HeyGen's `/v2/video/generate` API.

## 🎬 What This Skill Does

Creates high-quality avatar videos with:
- **Custom avatars** - Use any HeyGen avatar or your own
- **Multiple voices** - 100+ voices across 20+ languages
- **Exact scripts** - Full control over what your avatar says
- **Professional backgrounds** - Solid colors, images, or custom backgrounds
- **Multi-scene videos** - Combine multiple scenes with different settings
- **Test mode** - Generate watermarked videos without consuming credits

## ⚡ Quick Start

### 1. Get Your API Key

Sign up at [HeyGen](https://www.heygen.com) and get your API key from the [HeyGen Dashboard](https://app.heygen.com/settings/api).

### 2. Set Environment Variable

```bash
export HEYGEN_API_KEY="your_api_key_here"
```

Or add to `.env`:
```
HEYGEN_API_KEY=sk_V2_...
```

### 3. Generate Your First Video

```python
import requests

api_key = "your_api_key"
headers = {
    "X-Api-Key": api_key,
    "Content-Type": "application/json"
}

payload = {
    "video_inputs": [
        {
            "character": {
                "type": "avatar",
                "avatar_id": "0338a9dd5c0c442f99cb5cab52c9b3c1",
                "avatar_style": "normal"
            },
            "voice": {
                "type": "text",
                "input_text": "Hello! Welcome to HeyGen.",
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
}

response = requests.post(
    "https://api.heygen.com/v2/video/generate",
    headers=headers,
    json=payload
)

video_id = response.json()["data"]["video_id"]
print(f"Video ID: {video_id}")
```

## 📚 Full Documentation

See [SKILL.md](SKILL.md) for:
- Complete API reference
- All request parameters
- Multi-scene videos
- Error handling
- Best practices

## 🔥 Common Issues & Solutions

### ❌ Error: "character is invalid"

**Wrong:**
```json
"avatar": {
  "avatar_id": "..."
}
```

**Correct:**
```json
"character": {
  "type": "avatar",
  "avatar_id": "..."
}
```

### ❌ Error: "avatar_id not found"

List available avatars:
```bash
curl -X GET "https://api.heygen.com/v2/avatars" \
  -H "X-Api-Key: $HEYGEN_API_KEY"
```

### ❌ Error: "voice_id not found"

List available voices:
```bash
curl -X GET "https://api.heygen.com/v2/voices" \
  -H "X-Api-Key: $HEYGEN_API_KEY"
```

### ❌ Video URL returns "MissingKeyPair"

URLs are temporary. Regenerate in production mode (not test mode).

## 🧪 Test Mode

Generate videos without consuming credits (adds watermark):

```python
payload = {
    "video_inputs": [...],
    "test": True
}
```

## 📊 Workflow

1. **List avatars** → Pick one
2. **List voices** → Select voice matching avatar
3. **Write script** → What avatar should say
4. **Generate video** → API returns video_id
5. **Poll status** → Wait for completion
6. **Download** → Get final video URL

## 🎨 Avatar Styles

| Style | Effect |
|-------|--------|
| `"normal"` | Full-body avatar (default) |
| `"closeUp"` | Head and shoulders |
| `"circle"` | Avatar in circle frame |

## 🌍 Multi-Scene Videos

Combine multiple scenes in one video:

```python
payload = {
    "video_inputs": [
        {
            "character": {"type": "avatar", "avatar_id": "..."},
            "voice": {"type": "text", "input_text": "Scene 1", "voice_id": "..."},
            "background": {"type": "color", "color": "#FFFFFF"}
        },
        {
            "character": {"type": "avatar", "avatar_id": "..."},
            "voice": {"type": "text", "input_text": "Scene 2", "voice_id": "..."},
            "background": {"type": "color", "color": "#F0F0F0"}
        }
    ]
}
```

## 📈 Polling for Completion

```python
import time

video_id = "ebabaf51f329413bbe83b61c37983d97"

for i in range(60):  # Max 5 minutes
    response = requests.get(
        f"https://api.heygen.com/v2/videos/{video_id}",
        headers=headers
    )
    data = response.json()["data"]
    status = data["status"]
    
    if status == "completed":
        print(f"✅ Video ready: {data['video_url']}")
        break
    elif status == "failed":
        print(f"❌ Failed: {data.get('error')}")
        break
    
    print(f"⏳ Processing... {data.get('progress', 0)}%")
    time.sleep(5)
```

## 🚀 Best Practices

✅ **Always validate** avatar_id and voice_id before generating
✅ **Use test mode** for development
✅ **Poll with 5-10 second intervals** (don't spam the API)
✅ **Set generous timeouts** (videos take 5-15 minutes)
✅ **Store video URLs immediately** (they expire after 24 hours)
✅ **Handle errors gracefully** for failed videos
✅ **Match avatar and voice gender** for natural results

## 📖 References

- [HeyGen API Docs](https://docs.heygen.com)
- [Avatar API Reference](https://docs.heygen.com/reference/list-avatars)
- [Voice API Reference](https://docs.heygen.com/reference/list-voices)
- [Video Generation Reference](https://docs.heygen.com/reference/create-an-avatar-video-v2)
- [HeyGen Pricing](https://www.heygen.com/pricing)

## 💡 Examples

### Simple Greeting

```python
payload = {
    "video_inputs": [{
        "character": {
            "type": "avatar",
            "avatar_id": "0338a9dd5c0c442f99cb5cab52c9b3c1",
            "avatar_style": "normal"
        },
        "voice": {
            "type": "text",
            "input_text": "Hello, welcome!",
            "voice_id": "b270a326d0b54911bc209c2b7539cc73"
        },
        "background": {
            "type": "color",
            "color": "#FFFFFF"
        }
    }]
}
```

### Product Demo (Multi-Scene)

```python
payload = {
    "video_inputs": [
        {
            "character": {"type": "avatar", "avatar_id": "avatar1"},
            "voice": {"type": "text", "input_text": "Check out our new product!", "voice_id": "voice1"},
            "background": {"type": "color", "color": "#E8F4F8"}
        },
        {
            "character": {"type": "avatar", "avatar_id": "avatar2"},
            "voice": {"type": "text", "input_text": "It's amazing!", "voice_id": "voice2"},
            "background": {"type": "color", "color": "#F0F0F0"}
        }
    ]
}
```

## 🔐 Security

⚠️ **NEVER commit your API key to GitHub**
- Use `.env` files (add to `.gitignore`)
- Use environment variables
- Use secure secret management

## 🐛 Troubleshooting

**Videos take too long?**
- Normal processing time: 5-15 minutes
- Check status with polling endpoint
- Don't regenerate immediately

**Avatar not visible?**
- Check `character.type` is `"avatar"` (not `avatar`)
- Verify `avatar_id` is correct
- Use `avatar_style: "normal"` for standard visibility

**Voice sounds wrong?**
- Match voice gender to avatar
- Check voice language matches script
- Use avatar's `default_voice_id` for best results

**Getting 403 errors?**
- Verify API key is valid
- Check rate limits (API dashboard)
- Ensure sufficient credits

## 📝 License

This skill is provided as-is for use with HeyGen API.

## 🤝 Support

Issues? Check:
1. [HeyGen API Docs](https://docs.heygen.com)
2. [SKILL.md](SKILL.md) documentation
3. API error messages

---

**Made with ❤️ by Nolah for Florian** 🪼
