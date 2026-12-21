---
type: discovery
title: Listed available skills for agent
description: skills_list returned a catalog of skill definitions with names, descriptions, and categories
resource: agentmemory://observation/obs_mv2n6jh4_44fea5d6c54d
tags: ["skills_list tool", "skill catalog", "Cloudflare Durable Objects", "G-code / PrusaSlicer", "macOS automation", "Hermes", "discovery"]
timestamp: 2026-10-10T17:02:11.219125+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 2
confidence: 1
---
# Summary

The agent called skills_list with an empty input and received a catalog of available skills. This establishes the skill inventory for the session, covering Cloudflare, G-code/3D printing, macOS/Apple automation, Hermes, and miscellaneous utilities.

## Facts
- Available skills include api-key-testing (verify vendor API keys, probe unknown API endpoints), cloudflare-one-migrations (plan migrations from Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, SASE to Cloudflare One), diy (DIY project assistant), durable-objects (Cloudflare Durable Objects, Workers, wrangler, Vitest testing), dxf-colorize (colorize DXF shapes for UV print), gcode-resume (resume failed 3D print from G-code at a given Z height for PrusaSlicer/Prusa XL), gcode-stacked-prints (fill stacked-print air gaps with a separator layer), hermes-multi-machine-sync (sync Hermes state across machines), hermes-slash-command-dispatch (fix empty-arg dispatch bugs and commands missing from autocomplete), name-assistant (standardized English naming), openwarp-providers (OpenWarp BYOP/Kilo provider errors and keychain), project-name-master (project naming), sandbox-migrate-to-next (port Cloudflare Sandbox from stable @cloudflare/sandbox to @cloudflare/sandbox@next 1.0 preview), slicer-automation (script PrusaSlicer via Lua plugins or CLI), terminal-tool-selection (Desktop Commander shell; read_terminal views only), texas-landlord-tenant (Texas eviction notices and court evidence filings), and z-diag-probe (diagnostic probe)
- Apple-category skills include apple-mail (search/read Apple Mail on disk), apple-notes (edit Apple Notes via osascript; apple-mcp is read-only), bettertouchtool (BTT desktop automation, MCP interaction, trigger/action management, data file locations), macos-computer-use (drive macOS desktop in background with computer_use tool), and macos-integrations (description truncated in output)
- The skills_list output was truncated after the macos-integrations entry, so additional skills may exist beyond what was returned

## Concepts
- skills_list tool
- skill catalog
- Cloudflare Durable Objects
- G-code / PrusaSlicer
- macOS automation
- Hermes

_Importance: 2 · Confidence: 1_
