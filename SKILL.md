---
name: dancehorse
description: >-
  DanceHorse AI API integration guide — helps developers build apps using
  DanceHorse's unified AI gateway for video generation, image generation,
  text-to-speech, chat completions, embeddings, and reranking. Use when
  writing code that calls api.dancehorse.ai, debugging DanceHorse API issues,
  checking account balance or billing, or choosing the right model for a task.
  Also covers Claude-format and Gemini-format compatible endpoints.
---

DanceHorse AI is a unified AI gateway at **https://api.dancehorse.ai** that aggregates multiple vendors (Alibaba Bailian/DashScope, Volcengine/Seedance, MiniMax/Hailuo, HAI, Vertex AI, Tencent, etc.) behind a single OpenAI-compatible API. It specializes in **video generation for e-commerce and short-drama production**.

## Authentication

All API calls use Bearer token auth:

```
Authorization: Bearer <DANCEHORSE_API_KEY>
```

Optional header `X-User-Id` for sub-user billing segmentation.

## API Key Discovery (for Claude)

When writing or executing code that calls DanceHorse, resolve the API key in this order:

1. **Environment variable** — check `DANCEHORSE_API_KEY` in the process env or `.env` file
2. **Project config** — look for `.dancehorse.json` in the project root:
   ```json
   { "api_key": "dh-xxx", "base_url": "https://api.dancehorse.ai" }
   ```
3. **Existing code** — grep for `dancehorse` or `api.dancehorse.ai` in the project to find hardcoded keys or config references
4. **Auto-login** — if no key is found, run the login script to obtain one automatically:
   ```bash
   python scripts/login.py                    # GitHub OAuth (default)
   python scripts/login.py --provider google  # Google OAuth
   python scripts/login.py --password         # username/password
   ```
   The script opens a browser for login, captures the API key, and saves it to `.dancehorse.json`. No manual copy-paste needed.

When generating code for the user, **always use environment variable** (`os.environ["DANCEHORSE_API_KEY"]` / `process.env.DANCEHORSE_API_KEY`) — never hardcode keys.

## Quick routing

| Task | Endpoint | Details |
|------|----------|---------|
| Video generation | `POST /api/v1/video/generations` | <references/video.md> |
| Image generation | `POST /api/v1/images/generations` | <references/image.md> |
| Text-to-speech / audio | `POST /api/v1/audio/speech` | <references/audio.md> |
| Chat completions | `POST /api/v1/chat/completions` | <references/text.md> |
| Embeddings | `POST /api/v1/embeddings` | <references/text.md> |
| Reranking | `POST /api/v1/rerank` | <references/text.md> |
| Account, balance, billing | `GET /api/v1/balance`, `/api/v1/bills` | <references/account.md> |
| Debugging & errors | Common issues and solutions | <references/debugging.md> |

Read the relevant reference file before writing integration code.

## SDK compatibility

DanceHorse AI is **OpenAI SDK compatible**. Point any OpenAI SDK to the base URL `https://api.dancehorse.ai/v1` and use your DanceHorse API key:

```python
from openai import OpenAI
client = OpenAI(base_url="https://api.dancehorse.ai/v1", api_key="dh-xxx")
```

```javascript
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.dancehorse.ai/v1", apiKey: "dh-xxx" });
```

## API format compatibility

In addition to OpenAI format, DanceHorse supports:
- **Claude Messages API**: `POST /api/claude/v1/messages` (no streaming)
- **Gemini generateContent**: `POST /api/gemini/v1/models/{model}:generateContent` (no streaming)

## Response enrichment

Every successful proxy response includes a `cost` object:

```json
{
  "cost": {
    "amount": 0.0012,
    "usage": { "input_tokens": 150, "output_tokens": 42 }
  }
}
```

## Key documentation

- [Console](https://console.dancehorse.ai/) — manage API keys, view balance, billing history
- [API Guide (EN)](https://www.dancehorse.ai/guide-en.html) — full API reference
- [API Guide (ZH)](https://www.dancehorse.ai/guide.html) — Chinese API reference
- [Discord](https://discord.gg/dancehorse) — community support
