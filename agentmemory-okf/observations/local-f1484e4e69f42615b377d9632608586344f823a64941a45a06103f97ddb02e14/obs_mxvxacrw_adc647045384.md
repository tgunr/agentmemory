---
type: FileRead
title: Read Hermes config.yaml provider and enabled module lists
description: Read lines 800-839 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxvxacrw_adc647045384
tags: ["Hermes configuration", "YAML config", "AI provider integration", "feature flags", "fileread"]
timestamp: 2026-12-20T14:09:49.098256+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The agent read a truncated section of the Hermes configuration YAML file, revealing lists of disabled AI providers and enabled feature modules. This shows which LLM providers and local services are configured in the Hermes system, with more content available beyond line 839.

## Facts
- Read /Users/davec/.hermes/config.yaml with offset=800, limit=40
- File has 1245 total lines, 30982 bytes, content was truncated
- Lines 800-819 list disabled providers: nvidia-provider, ollama-cloud-provider, openai, openai-codex, openai-codex-provider, openai-provider, opencode-zen-provider, photon-platform, qwen-oauth-provider, reminders-kanban, security-guidance, simplex-platform, spotify, stepfun-provider, teams-platform, teams_pipeline, xai, xai-provider, xiaomi-provider, zai-provider
- Lines 820-839 list enabled modules: agentmemory_observer, browser/browser_use, cua-spaces, dashboard_auth/nous, dashboard_auth/self_hosted, disk-cleanup, google, hermes-mobile-app-connector, homeassistant, image_gen/fal, kanban-empowered, kanban-graph, kilocode-provider, memory-wiki, obsidian, openrouter-provider, personal-assistant, qqbot, web-search-plus
- Hint suggests continuing read at offset=840

## Concepts
- Hermes configuration
- YAML config
- AI provider integration
- feature flags

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
