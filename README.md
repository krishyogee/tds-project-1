---
title: LLM Code Deployment System
emoji: 🐋
colorFrom: blue
colorTo: green
sdk: docker
python_version: "3.13"
app_file: main.py
pinned: false
---

# LLM Code Deployment System

Automated system to generate, deploy, and update web applications using LLMs with GitHub Pages, Vercel, or Hugging Face Spaces.

## Overview

- **Build Phase**: Receive brief → generate code → deploy to GitHub Pages
- **Revise Phase**: Accept updates → modify code → redeploy

## Features

- LLM-powered code generation (Gemini 2.5 Flash, fallback GPT-4)
- Automated GitHub repository creation & Pages deployment
- Multi-round support (initial build & revisions)
- Secret-based request verification
- Professional README & MIT license generation
- Retry logic for API and GitHub operations

## Prerequisites

- Python 3.13+
- GitHub account + Personal Access Token (`repo`, `workflow`, `admin:repo_hook`)
- Gemini API key or OpenAI-compatible key
- `uv` package manager
- Optional: Docker for containerized deployment

## Setup

### Install Dependencies
```bash
uv sync
```

### Configure Environment Variables
```bash
cp .env.example .env
```

Set the following in `.env`:
- `GITHUB_TOKEN` – GitHub personal access token
- `GITHUB_USERNAME`
- `OPENAI_API_KEY` – Gemini or OpenAI key
- `SECRET` – shared secret for API verification
- `PORT` – optional (default 5000)
- `AIPIPE_AKI_KEY` – optional fallback API token

### Verify Configuration
```bash
uv run check_config.py
```

---

## Usage

### Run Server
```bash
uv run main.py
```
Accessible at `http://localhost:5000` (or `$PORT`).

### Docker
```bash
docker build -t llm-deploy:latest .
docker run --env-file .env -p 5000:5000 llm-deploy:latest
```

### Deploy to Vercel
```bash
npm i -g vercel
vercel
vercel dev
vercel --prod
```

### Deploy to Hugging Face Spaces
1. Create new Docker Space: [Hugging Face Spaces](https://huggingface.co/new-space?sdk=docker)
2. Add secrets in Space settings: `GITHUB_TOKEN`, `GITHUB_USERNAME`, `OPENAI_API_KEY`, `SECRET`, `AIPIPE_AKI_KEY`
3. Push code:
```bash
git remote add hf https://huggingface.co/spaces/{username}/{spacename}
git push hf main
```
4. API available at:
```
https://{username}-{spacename}.hf.space/api-endpoint
https://{username}-{spacename}.hf.space/health
```

---

## API Endpoints

### POST `/api-endpoint`
Request:
```json
{
  "email": "user@example.com",
  "secret": "SECRET_KEY",
  "task": "captcha-solver",
  "round": 1,
  "nonce": "abc123",
  "brief": "Build a captcha solver page",
  "checks": ["MIT license", "README professional", "Page works"],
  "evaluation_url": "https://example.com/notify",
  "attachments": []
}
```

Response:
```json
{
  "status": "success",
  "message": "Successfully processed round 1",
  "repo_url": "https://github.com/username/repo",
  "pages_url": "https://username.github.io/repo/",
  "commit_sha": "abc123def"
}
```

### GET `/health`
Response:
```json
{"status": "healthy"}
```

---

## Architecture

1. **Config** – Load env, setup API & GitHub clients
2. **Request Handler** – Validate, verify secret, orchestrate workflow
3. **File Handler** – Process attachments & data URIs
4. **Code Generator** – Generate or update code using LLM
5. **GitHub Manager** – Create/update repos, add LICENSE, manage Pages
6. **API Notifier** – Notify evaluation API with retries

---

## Round 2 Handling

- Detect `round: 2` → fetch existing repo → generate updated code → update files & README → notify evaluation API

---

## Security

- Secret verification
- No secrets in git
- Environment variables for sensitive data
- `.env` excluded from git

---

## Troubleshooting

- GitHub token must have `repo`, `workflow`, `admin:repo_hook`
- Verify Gemini/OpenAI API key and credits
- GitHub Pages may take 1-2 minutes to deploy
- Change `PORT` in `.env` if already in use

---

## Submission

1. Provide API URL: `{deployment_url}/api-endpoint`
2. Provide `SECRET` used in `.env`
3. Provide GitHub repo URL (make it public before submission)

---

## License

MIT License – see LICENSE file