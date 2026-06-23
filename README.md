# openclaw

Personal [OpenClaw](https://github.com/openclaw/openclaw) config and custom extensions.

## Contents

- `openclaw.json` — gateway/agent config. **Secrets are redacted** (`<REDACTED>`) for:
  - `env.ANTHROPIC_API_KEY`
  - `gateway.auth.token`
  - `models.providers.perplexity.apiKey`
  - `plugins.entries.perplexity.config.webSearch.apiKey`

  Fill these in locally (or via environment variables) before using this config — do not commit real values here.
- `extensions/openclaw-web-search/` — custom plugin that adds `ollama_web_fetch` (web page fetch via a local Ollama server).

## Not included

Chat session history, memory files, device pairing data, task history, and config backups are intentionally excluded since they may contain personal data or secrets.
