# YouTube OS — Setup & Operations Guide

## Quick Start

All runtime code lives in `agents/youtube-automation-agent/` (no duplicate engine). A convenience launcher `youtube-os.cmd` is provided at the workspace root.

### 1. Run Interactive Sandbox (No API Keys Required)
```powershell
cd "C:\anti gravity\engine maker\agents\youtube-automation-agent"
npm run demo
```
Open `http://localhost:3456`.

### 2. Run Full Production Studio
```powershell
cd "C:\anti gravity\engine maker\agents\youtube-automation-agent"
npm run walkthrough   # Configure AI providers & optional YouTube OAuth
npm start             # Launch Dashboard + Scheduler + YouTube OS
```

### 3. YouTube OS CLI Commands
From `C:\anti gravity\engine maker`:
```powershell
.\youtube-os.cmd os modules
.\youtube-os.cmd os monitor
.\youtube-os.cmd os blueprint "Why Perfect Railroads Do Not Work" --style explainer --length short
.\youtube-os.cmd os run yt-hooks --json '{"topic":"Solid State Batteries"}'
.\youtube-os.cmd os verify "C:\path\to\video.mp4" --subs "C:\path\to\captions.srt" --aspect 16:9
.\youtube-os.cmd os report daily
.\youtube-os.cmd os backup
```

### 4. Security & Environment Variables
Copy `agents/youtube-automation-agent/.env.example` to `.env` (never commit `.env` or OAuth tokens):
- `API_KEY` — protects all mutating `/api/*` and `/api/os/*` routes (`x-api-key` header)
- `HOST=127.0.0.1` — loopback-only by default
- `YOUTUBE_DAILY_QUOTA=10000` — local quota tracking ceiling
- `MONITOR_INTERVAL_MS=900000` — background monitoring interval (15 min default)
- `MAX_CONCURRENT_JOBS=2` — orchestrator concurrency limit
- `NOTIFICATION_WEBHOOK_URL` — optional Slack/Discord webhook for critical alerts

### 5. Running Tests
```powershell
cd "C:\anti gravity\engine maker\agents\youtube-automation-agent"
npm test
node --test tests/youtube-os.test.js
# Optional headless browser UI test:
npx playwright install chromium
npm run test:dashboard
```

### 6. MCP Integration
Add to your MCP client config:
```json
{
  "mcpServers": {
    "youtube-os": {
      "command": "node",
      "args": ["C:\\anti gravity\\engine maker\\agents\\youtube-automation-agent\\mcp\\server.js"]
    }
  }
}
```
Exposes 17 tools including `get_ytos_overview`, `run_ytos_module`, `run_content_blueprint`, `verify_production_final`, `check_monitoring_health`, and `generate_ytos_report`.
