---
type: discovery
title: Search results for execute_code and Modal credentials
description: Searching session history for backend execution details
resource: agentmemory://observation/obs_mt7t0g4g_218bc93e651f
tags: ["Modal backend", "execute_code tool", "browser-use plugin", "credential management", "discovery"]
timestamp: 2026-08-24T22:24:50.840501+00:00
source: agentmemory
session_id: 20260824_172006_c367e4
importance: 6
confidence: 1
---
# Summary

The search identified critical information regarding tool backends. Specifically, it revealed that `execute_code` relies on Modal credentials and that the `browser-use` plugin is a cloud-only service requiring a specific API key.

## Facts
- The `execute_code` tool uses a Modal backend.
- `execute_code` requires Modal credentials to function.
- If Modal credentials are missing, the tool cannot fallback to shell execution.
- The `browser-browser-use` plugin is a cloud-only backend located at `~/.hermes/hermes-agent/plugins/browser/browser_use/`.
- The `browser-browser-use` plugin requires a `BROWSER_USE_API_KEY`.

## Concepts
- Modal backend
- execute_code tool
- browser-use plugin
- credential management

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/plugins/browser/browser_use/`

_Importance: 6 · Confidence: 1_
