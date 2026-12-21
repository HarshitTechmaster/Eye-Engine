# YouTube OS — Architecture & Existing Environment Audit

## 1. Existing Environment Audit (Phase 1)

Inspected workspace root: `C:\anti gravity\engine maker`

### Preserved Working Systems (Reused, Not Duplicated)
| Existing Component | Location | Role in YouTube OS |
| --- | --- | --- |
| **YouTube Automation Agent v3.0.0** | `agents/youtube-automation-agent/` | Primary core runtime: Express API, SQLite DB (3,243 lines), 7 AI agents, 35 utility services, multi-channel workspace isolation (`AsyncLocalStorage`), SSE hub, cron scheduler, CLI, MCP server, dark-mode studio dashboard. |
| **7 Existing Agents** | `agents/youtube-automation-agent/agents/` | Strategy, Script Writer, Thumbnail Designer, SEO Optimizer, Production Management, Publishing & Scheduling, Analytics & Optimization. |
| **35 Existing Services** | `agents/youtube-automation-agent/utils/` | Provenance Desk, DarkzSEO, Channel Learning Engine, Scene-Aware Retention, Growth Experiments, Opportunity Radar, Audience Engagement, Kinetic Captions (ASS/SRT), Broadcast Audio Mastering (-14 LUFS + lexicon), Multi-provider AI Text & Video, Shorts Repurposing (9:16), 10-Language Localization, Source Ingest, Export Pack, Run Receipts, Feed Simulator, Production Readiness, Resumable Generation Checkpoints, Credential Manager. |
| **Competitive Analysis Skill** | `skills/yt-competitive-analysis/analyze.py` | Bridged by `ResearchEngine` (`yt-competitors`) when `YOUTUBE_API_KEY` is configured. |
| **Clip Pipeline Skill** | `skills/video-clip-pipeline/` | Detected & referenced by `ProductionEngine` capabilities (`scored_pipeline.py`, OpenCV). |
| **Measured Style Pack** | `execution/ricks-clips/` | Reused directly by `yt-edit` & `yt-animation` (`look.cube` 33-point 3D LUT, `grade.json`, `cadence.json`, 9 plates, 12 stills). |
| **Local Media & AI Runtimes** | System PATH + Python 3.12 | Node `v24.19.0`, npm `11.17.0`, FFmpeg/FFprobe `9.0.2`, Python `3.12.10` (`PIL`, `cv2`, `numpy`, `faster_whisper`, `edge_tts`, `yt_dlp`, `requests`, `psutil`, `googleapiclient`, `openai`, `google.genai`). |
| **Companion Folders** | `agents/Agent-Reach/`, `agents/ai-marketing-skills/`, `agents/harness2/`, `agents/ruflo/`, `skills/` | Preserved completely untouched. |

### Duplicate / Gap Summary
- No duplicate core engine was created. Instead, the new **YouTube OS** layer (`agents/youtube-automation-agent/os/`) extends the existing `youtube-automation-agent` cleanly with shared SQLite persistence, workspace isolation, Express routes (`/api/os/*`), MCP tools, CLI commands (`os *`), and dashboard views.
- Existing baseline test suite passed **61/61 tests** prior to extension (note: `tests/dashboard.test.js` requires `npx playwright install chromium` to launch headless Chromium).

## 2. YouTube OS Architecture

```mermaid
flowchart TD
    UI["Centralized Dashboard (18 Sections)"] --> API["Express API (/api/* + /api/os/*)"]
    CLI["CLI (youtube-os.cmd / bin/cli.js os)"] --> OS["YouTubeOS Facade (os/index.js)"]
    MCP["MCP Server (mcp/server.js — 17 tools)"] --> OS
    API --> OS

    OS --> ORCH["OrchestrationEngine (DAG, Locks, Retry, Audit, Backups)"]
    ORCH --> RES["ResearchEngine (yt-research, ideas, trends, competitors, viral, factcheck, sources)"]
    ORCH --> STR["StrategyPlanner (yt-plan, calendar, strategy, series, priorities)"]
    ORCH --> SCR["ScriptEngine (yt-script, hooks, story, retention, scenes, dialogue)"]
    ORCH --> PKG["PackagingEngine (yt-package, title, thumbnail, seo, chapters, metadata)"]
    ORCH --> PRD["ProductionEngine (yt-production, voice, visuals, animation, sound, music, subtitles, edit, shorts, render, assets)"]
    ORCH --> VER["VerificationEngine (9 independent QA gates using real FFprobe/FFmpeg)"]
    ORCH --> PUB["PublishingEngine (yt-publish, schedule, upload, publish-verify)"]
    ORCH --> MON["MonitoringEngine (Channel, Video, Competitor, Comments, Production, Infra, Quota, Alerts, Issues)"]
    ORCH --> ANA["AnalyticsEngine (yt-analytics, retention, audit, performance, recommendations, report)"]

    RES --> DB[("SQLite (Existing + 20 YouTube OS tables)")]
    STR --> DB
    SCR --> DB
    PKG --> DB
    PRD --> DB
    VER --> DB
    PUB --> DB
    MON --> DB
    ANA --> DB
    ORCH --> DB
```

## 3. Core Reliability & Security Invariants
- **Task State Machine:** `PENDING → RUNNING → VERIFYING → COMPLETED / FAILED / NEEDS_ATTENTION` (plus `CANCELLED`). Illegal transitions throw.
- **Exclusive Resource Locking:** `task_locks` table prevents two agents from concurrently overwriting the same output file or production resource.
- **Bounded Retry & Failure Classification:** Categorizes `transient`, `rate_limit`, `timeout`, `lock_conflict` (retryable with exponential backoff) vs `auth`, `validation`, `dependency`, `fatal`, `cancelled` (no retry loop).
- **Secret Redaction:** `redactSecrets()` scrubs keys/tokens/passwords from `execution_logs` and `audit_trail`. No secrets are ever stored in source code.
- **Strict Honesty:** Unconfigured APIs (YouTube Data/Analytics API, trends, publish verification) return explicit `requires_credentials` / `unavailable` status with freshness notices (`24–72h` YouTube Analytics lag). Simulated analytics are strictly excluded from baselines and recommendations.
- **API Authentication:** Mutating `/api/os/*` routes enforce `requireAPIKey()` (`x-api-key` timing-safe compare when `API_KEY` is configured; loopback-only default).
