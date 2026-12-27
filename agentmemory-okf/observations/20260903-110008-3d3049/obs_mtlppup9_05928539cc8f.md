---
type: discovery
title: BetterTouchTool skill: MCP server enablement and configuration
description: Loaded full skill doc for BTT desktop automation integration
resource: agentmemory://observation/obs_mtlppup9_05928539cc8f
tags: ["BetterTouchTool MCP server", "macOS defaults domain", "Setapp bundle identifier", "desktop automation", "discovery"]
timestamp: 2026-09-03T16:01:24.137390+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 7
confidence: 1
---
# Summary

The skill document details BTT's MCP server architecture, how to enable it (defaults-based, bundle-specific domain), verify connectivity, and configure AI assistants per-trigger. Key pitfall: Setapp uses a different defaults domain than standalone, so writing to the wrong domain has no effect. Full enablement recipe lives in references/mcp-server-enablement.md.

## Facts
- BTT runs a local MCP server at http://127.0.0.1:64832/mcp; Hermes connects via config.yaml under mcp_servers.BetterTouchTool
- External MCP server is off by default and controlled by defaults keys on the active BTT bundle, not the BTT preset editor
- Standalone bundle ID: com.hegenberg.BetterTouchTool; Setapp bundle ID: com.hegenberg.bettertouchtool-setapp (different domain)
- Enable server: defaults write <domain> BTTExternalMCPServerEnabled -bool true; defaults write <domain> BTTExternalMCPServerPort -int 64832; then killall BetterTouchTool
- Verify with curl POST tools/list to http://127.0.0.1:64832/mcp; 200 means success, 000/connection refused means disabled or not restarted
- BTT AI assistants are configured per-trigger action, not in Settings > Advanced; each has model, API URL, API type, API key, skills
- Data layer: SQLite DB + plists in ~/Library/Application Support/BetterTouchTool/
- Sessionful tool calls (needed for activate_btt_assistant persistence) require initialize call capturing Mcp-Session-Id header

## Concepts
- BetterTouchTool MCP server
- macOS defaults domain
- Setapp bundle identifier
- desktop automation

## Files
- `~/.hermes/skills/bettertouchtool/SKILL.md`

_Importance: 7 · Confidence: 1_
