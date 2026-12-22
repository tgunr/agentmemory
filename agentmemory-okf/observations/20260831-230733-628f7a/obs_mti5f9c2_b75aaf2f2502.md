---
type: CommandRun
title: Inspected Hermes browser configuration
description: grep -iA6 'browser' ~/.hermes/config.yaml and profiles/default/config.yaml
resource: agentmemory://observation/obs_mti5f9c2_b75aaf2f2502
tags: ["Hermes configuration", "browser configuration", "MCP tools", "YAML configuration", "commandrun"]
timestamp: 2026-09-01T04:09:59.037834+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

Ran a grep command to inspect browser-related settings in the Hermes configuration files at ~/.hermes/config.yaml and ~/.hermes/profiles/default/config.yaml. The output reveals browser timeout/session settings, cloud provider configuration, checkpoint limits, provider lists, and disabled MCP tools (browser-tools and iMCP) in the default profile. This is configuration reconnaissance with no changes made.

## Facts
- Command exit code: 0
- ~/.hermes/config.yaml browser section: inactivity_timeout: 120, command_timeout: 30, record_sessions: false, allow_private_urls: false, engine: auto, auto_local_for_private_urls: true
- Additional config found: cloud_provider: browser-use, use_gateway: true; checkpoints enabled: true, max_snapshots: 20, max_total_size_mb: 500, max_file_size_mb: 10
- Provider lists include: browser-browserbase, browser-firecrawl, copilot-acp-provider, copilot-provider, deepseek-provider, discord-platform, gemini-provider, gmi-provider, browser/browser_use, custom-provider, dashboard_auth/nous, disk-cleanup, image_gen/fal, kilocode-provider
- hooks_auto_accept: false
- ~/.hermes/profiles/default/config.yaml: browser-tools command /opt/homebrew/bin/browser-tools-mcp enabled: false; iMCP command /Applications/iMCP.app/Contents/MacOS/imcp-server enabled: false

## Concepts
- Hermes configuration
- browser configuration
- MCP tools
- YAML configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
