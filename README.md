# DanceHorse AI — Claude Code Skill

DanceHorse AI API integration skill for Claude Code. Provides code examples, debugging guides, and one-command login.

## Install

```bash
# Clone into your project's skill directory
mkdir -p .claude/skills
git clone https://github.com/shupivot-dev/dancehorse-skill.git .claude/skills/dancehorse
```

Or manually download and place under `.claude/skills/dancehorse/` or `.agents/skills/dancehorse/`.

## Login

```bash
# GitHub OAuth (opens browser)
python .claude/skills/dancehorse/scripts/login.py

# Google OAuth
python .claude/skills/dancehorse/scripts/login.py --provider google

# Username/password
python .claude/skills/dancehorse/scripts/login.py --password
```

API key is saved to `.dancehorse.json` in your project root.

## What it covers

- Video generation (text-to-video, image-to-video)
- Image generation
- Text-to-speech / audio
- Chat completions (OpenAI, Claude, Gemini format)
- Embeddings & reranking
- Account balance & billing
- Debugging common errors

## Structure

```
dancehorse/
├── SKILL.md              # Main skill definition
├── scripts/
│   └── login.py          # CLI auto-login
└── references/
    ├── video.md          # Video generation API
    ├── image.md          # Image generation API
    ├── audio.md          # TTS / audio API
    ├── text.md           # Chat / embeddings / rerank
    ├── account.md        # Balance, billing, models
    └── debugging.md      # Common errors & fixes
```
