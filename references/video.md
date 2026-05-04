# Video Generation

**Endpoint:** `POST /api/v1/video/generations`

Video generation is DanceHorse's core feature. The gateway handles async task submission and polling transparently — the client receives a synchronous response after the video is ready (up to 600s).

## Request

```json
{
  "model": "wan2.7-t2v",
  "prompt": "A product spinning on a white background, cinematic lighting",
  "duration": 5,
  "size": "9:16",
  "img_url": "https://example.com/image.jpg"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | Model ID (see available models below) |
| `prompt` | string | Yes | Text description of the video |
| `duration` | int | No | Video length in seconds (model-dependent, typically 5) |
| `size` | string | No | Aspect ratio: `"16:9"`, `"9:16"`, `"1:1"`, etc. |
| `img_url` | string | No | Reference image URL for image-to-video models |

## Response

```json
{
  "id": "chatcmpl-xxx",
  "choices": [{
    "message": {
      "content": [{"type": "video_url", "video_url": {"url": "https://..."}}]
    }
  }],
  "cost": {
    "amount": 0.15,
    "usage": { "duration_seconds": 5 }
  }
}
```

## Available models

Use `GET /api/v1/models?modality=video` to list current models. Common ones:

| Model ID | Vendor | Type | Notes |
|----------|--------|------|-------|
| `wan2.7-t2v` | Alibaba Bailian | Text-to-video | High quality, general purpose |
| `wan2.7-i2v` | Alibaba Bailian | Image-to-video | Requires `img_url` |
| `seedance-1.0` | Volcengine | Text-to-video | ByteDance Seedance |
| `seedance-1.0-i2v` | Volcengine | Image-to-video | Requires `img_url` |
| `hailuo-video` | MiniMax | Text-to-video | Hailuo model |
| `hailuo-video-i2v` | MiniMax | Image-to-video | Requires `img_url` |

Model names containing `i2v`, `kf2v`, `animate`, `r2v`, or `reference` support image-to-video via `img_url`.

## Code examples

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.dancehorse.ai/v1", api_key="dh-xxx")

response = client.chat.completions.create(
    model="wan2.7-t2v",
    messages=[{"role": "user", "content": "A cat dancing in the rain"}],
    extra_body={"duration": 5, "size": "9:16"}
)
# Video URL in response.choices[0].message.content
```

### Python (httpx)

```python
import httpx

resp = httpx.post(
    "https://api.dancehorse.ai/api/v1/video/generations",
    headers={"Authorization": "Bearer dh-xxx"},
    json={
        "model": "wan2.7-t2v",
        "prompt": "A cat dancing in the rain",
        "duration": 5,
        "size": "9:16"
    },
    timeout=600
)
data = resp.json()
video_url = data["choices"][0]["message"]["content"][0]["video_url"]["url"]
cost = data["cost"]["amount"]
```

### cURL

```bash
curl -X POST https://api.dancehorse.ai/api/v1/video/generations \
  -H "Authorization: Bearer dh-xxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "wan2.7-t2v",
    "prompt": "A product showcase with smooth rotation",
    "duration": 5,
    "size": "16:9"
  }'
```

### Image-to-Video

```python
response = requests.post(
    "https://api.dancehorse.ai/api/v1/video/generations",
    headers={"Authorization": "Bearer dh-xxx"},
    json={
        "model": "wan2.7-i2v",
        "prompt": "The person starts walking forward",
        "img_url": "https://example.com/reference.jpg",
        "duration": 5,
        "size": "9:16"
    },
    timeout=600
)
```

## Billing

- Billed per second of generated video (CNY/second)
- Cost returned in `cost.amount` and `cost.usage.duration_seconds`
- If generation fails, no charge (automatic refund)

## Task history

Query past video tasks: `GET /api/v1/video/tasks?page=1&page_size=20`

Get single task: `GET /api/v1/video/tasks/{task_id}`

## Important notes

- Video generation is **async internally** but appears synchronous to the client
- Set HTTP timeout to **600 seconds** to accommodate long generations
- The `model` field in the request body determines routing, not the URL path
- Failed generations are automatically refunded
