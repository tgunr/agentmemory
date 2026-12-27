---
type: CommandRun
title: hermes doctor diagnostic run
description: All checks passed with warnings for optional dependencies and providers
resource: agentmemory://observation/obs_mtbjw84w_2ba3e48618b1
tags: ["hermes doctor", "optional dependencies", "memory provider", "skills hub", "profiles", "commandrun"]
timestamp: 2026-08-27T13:20:42.028947+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

The diagnostic completed successfully and reported all core checks as passed. Several optional integrations and system dependencies are unavailable, and the agentmemory plugin is not installed, so those warnings should be addressed only if the corresponding features are needed.

## Facts
- Command run in ~/.hermes/hermes-agent: hermes doctor, output tailed to 40 lines
- Core tools marked OK: video, video_gen, vision, x_search, kanban, web search (brave-free), web extract (firecrawl)
- Warnings: browser and browser-cdp system dependencies not met; discord and discord_admin missing DISCORD_BOT_TOKEN; feishu_doc and feishu_drive system dependencies not met; hermes-yuanbao, homeassistant, image_gen, and tts system dependencies not met
- Skills Hub directory exists; lock file OK with 9 hub-installed skill(s)
- Skills Hub warning: no GITHUB_TOKEN, 60 req/hr rate limit; recommends setting it in ~/.hermes/.env
- Memory Provider warning: agentmemory plugin not found; recommends running hermes memory setup
- 8 profiles found: ai=tencent/hy3:free; cc=kilo-auto/free; develop=/Users/davec/MCP_Local/turboqu; ollama=/Users/davec/MCP_Local/turboqu; personal=kilo-auto/free; ranch=kilo-auto/balanced; shop=tencent/hy3:free; systems=kilo-auto/efficient
- Final result: All checks passed

## Concepts
- hermes doctor
- optional dependencies
- memory provider
- skills hub
- profiles

_Importance: 4 · Confidence: 1_
