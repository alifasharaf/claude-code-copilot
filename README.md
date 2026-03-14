# Claude Code via GitHub Copilot

<p align="center">
<img alt="pipeline" src="https://github.com/user-attachments/assets/bdc80db2-97b2-4515-ae13-ef220ba3b21c" width="full"/>
</p>

Use **Claude Code for free** by routing it through your existing GitHub Copilot subscription.

This project runs a lightweight local proxy that translates between Anthropic's Messages API (which Claude Code speaks) and OpenAI's Chat Completions API (which GitHub Copilot speaks). No Anthropic API key needed — just your Copilot subscription.

<p align="center">
  <img src="assets/claude-copilot.png" alt="Claude Code via GitHub Copilot" width="full" />
</p>

## Features

- **Full API Translation** — Anthropic Messages API ↔ OpenAI Chat Completions, including streaming
- **Web Search** — Emulates Anthropic's `web_search_20250305` tool using DuckDuckGo Lite (free) or Brave Search API
- **Docker Support** — Run the proxy as an always-on container that survives reboots
- **Zero Dependencies** — Pure Node.js, no npm install needed

## Prerequisites

- GitHub account with an **active Copilot subscription** (Individual, Business, or Enterprise)
- [Node.js](https://nodejs.org/) 18+ (or [Docker](https://www.docker.com/))
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)

## Quick Start

### 1. Clone and authenticate
```bash
git clone https://github.com/samarth777/claude-code-copilot.git
cd claude-code-copilot
node scripts/auth.mjs
```

The auth script opens a GitHub device code flow in your browser. Your token is saved to `~/.claude-copilot-auth.json`.

### 2. Start Claude Code

**One-command launcher (recommended):**
```bash
./scripts/launch.sh
```

This auto-starts the proxy (via Docker if available, otherwise as a background process) and launches Claude Code.

**Or use Docker directly:**
```bash
docker compose up -d
ANTHROPIC_BASE_URL=http://localhost:18080 ANTHROPIC_API_KEY=copilot-proxy claude
```

The proxy runs with `restart: always` — it stays running across reboots.

### 3. Select your model

Inside Claude Code, use `/model` to switch between available models (Claude Opus, Sonnet, etc.).

## Web Search

The proxy emulates Anthropic's web search tool so Claude Code's WebSearch works automatically.

**Search providers:**
- **Brave Search API** — Best results. Set `BRAVE_API_KEY` env var (free tier: 2000 queries/month at [api.search.brave.com](https://api.search.brave.com/))
- **DuckDuckGo Lite** — Free, no API key needed (default)

## How It Works

Claude Code sends requests in Anthropic format → proxy translates to OpenAI format → forwarded to GitHub Copilot → responses translated back. No data is stored or logged.

## Troubleshooting

**"401 Unauthorized" from Copilot**
```bash
rm ~/.claude-copilot-auth.json
node scripts/auth.mjs
```

**"EADDRINUSE: address already in use"**
```bash
lsof -ti:18080 | xargs kill -9
```

**Proxy running but Claude Code shows errors**

Make sure both environment variables are set:
```bash
ANTHROPIC_BASE_URL=http://localhost:18080 ANTHROPIC_API_KEY=copilot-proxy claude
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `COPILOT_PROXY_PORT` | `18080` | Port for the local proxy |
| `COPILOT_PROXY_HOST` | `127.0.0.1` | Interface the proxy binds to. Keep as `127.0.0.1` (localhost only). Set to `0.0.0.0` only inside Docker where port-forwarding requires it. |
| `COPILOT_AUTH_FILE` | `~/.claude-copilot-auth.json` | Path to saved OAuth token |
| `BRAVE_API_KEY` | *(none)* | Brave Search API key for web search |
| `WEB_SEARCH_MAX_RESULTS` | `5` | Max search results per query |
| `MAX_BODY_SIZE` | `10485760` (10 MB) | Maximum request body size in bytes. Requests larger than this are rejected with HTTP 413. |

## Security

This proxy stores a GitHub OAuth token with Copilot access on disk and forwards all Claude Code traffic through it. The following vulnerabilities were identified and fixed; understanding the potential damage of each helps you assess any exposure if you were running an older version.

### Shell Injection (fixed)

**Damage potential — Critical / Remote Code Execution**

`scripts/auth.mjs` passed the `verification_uri` field from the GitHub device-code API response directly into `exec()` as a shell command string. A network-level attacker (e.g. a compromised DNS, MITM on an HTTP upgrade, or a malicious GitHub response) could have injected shell metacharacters in that field and executed arbitrary commands on the machine running the auth script — with the privileges of the user who ran it.

**Fix:** The URI is now validated with `new URL()` to confirm it is `https:`, and the browser is opened with `execFile()` (no shell) on macOS/Linux or `cmd /c start "" "<url>"` on Windows, so no shell interpretation occurs.

### Wildcard CORS (fixed)

**Damage potential — High / GitHub Copilot Token Abuse**

`proxy.mjs` set `Access-Control-Allow-Origin: *`, allowing any web page opened in a browser on the same machine to make cross-origin requests to the local proxy. A malicious website could silently relay requests through the proxy using the victim's stored Copilot token — consuming quota, exfiltrating conversation content, or performing actions on the victim's behalf.

**Fix:** The `Origin` header is now parsed with `new URL()` and only reflected back when the hostname is exactly `localhost`, `127.0.0.1`, or `[::1]` (IPv6 loopback), for both http and https schemes. All other origins receive no CORS header and are blocked by the browser.

### Unbounded Request Body (fixed)

**Damage potential — Medium / Denial of Service**

Neither body-reading loop had a size cap. An attacker with local network access (or a compromised Claude Code client) could send a request with a multi-gigabyte body, exhausting available memory and crashing the proxy process.

**Fix:** A `readBody()` helper using `Buffer.byteLength()` (correct for multi-byte UTF-8) enforces a configurable `MAX_BODY_SIZE` limit (default 10 MB) and returns HTTP 413 on excess.

### Proxy Bound to All Interfaces (fixed)

**Damage potential — High / Token Abuse from Local Network**

`server.listen(PORT)` without a hostname defaulted to `0.0.0.0`, making the proxy reachable from every interface — including Wi-Fi, Ethernet, and virtual adapters. Anyone on the same network (e.g. a shared office or coffee-shop Wi-Fi) could reach the proxy and use the victim's Copilot token without any authentication.

**Fix:** The server now defaults to binding on `127.0.0.1` via `COPILOT_PROXY_HOST`. Docker Compose sets `COPILOT_PROXY_HOST=0.0.0.0` inside the container (required for Docker port-forwarding) while restricting the host-side port binding to `127.0.0.1:18080:18080`.

## License

MIT
