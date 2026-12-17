---
type: discovery
title: Project structure and startup investigation
description: Analyzing README and package.json to understand runtime environment
resource: agentmemory://observation/obs_msfzceic_9ca2a8b0773e
tags: ["Python backend", "Vanilla JS", "Daemon management", "Process lifecycle", "discovery"]
timestamp: 2026-08-05T11:04:33.392108+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

The user investigated the project's entry points and execution model. The application is primarily a Python project using vanilla JavaScript, avoiding heavy frontend build steps, and provides several shell scripts for lifecycle management.

## Facts
- The project is a Python-based web UI with vanilla JS (no Node.js/bundler required for runtime).
- Startup methods include `python3 bootstrap.py`, `./start.sh`, or `./ctl.sh start`.
- Default port is 8787.
- `ctl.sh start` runs a background daemon and writes a PID file to `~/.hermes/webui.pid`.
- Logs are stored in `~/.hermes/webui.log`.
- `package.json` belongs to `hermes-webui-devtools`, suggesting it is for development tooling rather than the main application runtime.

## Concepts
- Python backend
- Vanilla JS
- Daemon management
- Process lifecycle

## Files
- `README.md`
- `package.json`
- `bootstrap.py`
- `start.sh`
- `ctl.sh`

_Importance: 5 · Confidence: 1_
