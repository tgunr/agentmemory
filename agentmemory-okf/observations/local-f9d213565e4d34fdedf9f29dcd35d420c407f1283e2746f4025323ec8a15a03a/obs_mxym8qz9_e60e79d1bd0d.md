---
type: CommandRun
title: Hermes environment reconnaissance: MCP servers, tools, and Google config
description: execute_code ran 5 terminal commands to inspect MCP server status, CLI tools, and Google Workspace setup
resource: agentmemory://observation/obs_mxym8qz9_e60e79d1bd0d
tags: ["MCP servers", "Hermes CLI", "Google Workspace OAuth", "yt-dlp", "gcloud configuration", "commandrun"]
timestamp: 2026-12-22T11:23:56.949784+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A code execution probed the Hermes agent environment to inventory MCP servers, available CLI tools (yt-dlp, gh, gcloud), Google Workspace OAuth setup arguments, and environment variables. The results show a partially configured environment with several MCP servers enabled, yt-dlp and gh installed, gcloud config present but the binary not on PATH, and Google API keys not active in .env. This matters for understanding what integrations are available to the agent and what needs configuration.

## Facts
- MCP servers enabled: agentmemory, cloudflare, docmost, redmine, zen, ollama-router; disabled: apple-mcp, basic-memory, browser-tools, canva, comfyui, hugging_face, iMCP, paypal, puppeteer, robinhood, stripe, NextCloud, BTT
- yt-dlp found at /home/davec/.local/bin/yt-dlp; gh at /usr/bin/gh; gcloud and yt not found in PATH
- ~/.config/gcloud exists containing active_config, config_sentinel, configurations, default_configs.db, gce, and logs
- google-workspace setup.py defines args: --check, --check-live, --client-secret, --auth-url, --auth-code, --revoke, --install-deps
- GOOGLE_API_KEY and GEMINI_API_KEY are commented out in ~/.hermes/.env; GOOGLE_CHAT_* entries appear as commented placeholder lines
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a; command duration 8038 ms, status ok

## Concepts
- MCP servers
- Hermes CLI
- Google Workspace OAuth
- yt-dlp
- gcloud configuration

## Files
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.config/gcloud`

_Importance: 5 · Confidence: 1_
