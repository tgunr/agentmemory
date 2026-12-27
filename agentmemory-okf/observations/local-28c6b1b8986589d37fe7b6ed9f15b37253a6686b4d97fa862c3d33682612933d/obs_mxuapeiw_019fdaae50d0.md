---
type: FileRead
title: Read Hermes desktop docs: settings, providers, custom endpoints
description: apps/docs/content/en/user-guide/desktop.md lines 505-545
resource: agentmemory://observation/obs_mxuapeiw_019fdaae50d0
tags: ["Electron flags configuration", "Custom endpoints API mode", "Provider settings agent targeting", "YAML pre-window reader", "fileread"]
timestamp: 2026-12-19T10:49:53.864717+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes desktop user guide covering YAML config for electron flags, the pre-window reader's limited YAML support, and extensive Settings/onboarding features including provider management, custom endpoints with API mode selection, OAuth, tool-backend installs, terminal font picker, and reasoning block display.

## Facts
- desktop.electron_flags YAML config example: --ozone-platform=x11 and --js-flags=--expose-gc
- Pre-window reader is a small YAML subset; other valid YAML indentations are ignored, logging a warning and falling back to Chromium defaults
- Settings panes cover providers/keys, model selection, toolset config, MCP servers, machines, session management
- Providers settings use an Accounts/API-keys UX with an "Applies to" agent selector; credential reads/edits target the selected agent, not the active chat agent
- Custom Endpoints settings include an API Mode selector: Auto-detect, Chat Completions, Responses API, Anthropic Messages
- API mode saved as providers.<id>.api_mode in config.yaml; Test sends a one-token request to the pinned route
- Test retains alias metadata (canonical_model, reasoning_effort) under agent.reasoning_overrides
- xAI Grok OAuth is a first-class provider; tool-backend installs and terminal font picker available from GUI
- Reasoning Blocks toggle maps to display.show_reasoning in config.yaml

## Concepts
- Electron flags configuration
- Custom endpoints API mode
- Provider settings agent targeting
- YAML pre-window reader

## Files
- `apps/docs/content/en/user-guide/desktop.md`

_Importance: 3 · Confidence: 1_
