---
type: Search
title: Search for "status bar" references in Hermes memory and skills
description: Located 8 matches across USER.md and Hermes UI/desktop skill docs describing status bar implementation and user preferences
resource: agentmemory://observation/obs_mxaekirl_6b368c0198a1
tags: ["status bar", "useStatusbarContributions", "StatusbarItem", "tui_gateway", "ui-tui", "desktop plugins", "Hermes UI", "StatusbarGatewaySwitcher", "search"]
timestamp: 2026-12-05T12:42:41.025348+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

A search for "status bar" across the Hermes home directory surfaced implementation details for both desktop and TUI status bars, plus the user's strong preference against cluttered horizontal status bars. These findings matter because any UI work must respect that preference and follow the documented plugin, tui_gateway, and ui-tui integration paths. The search result is informational and should guide future status bar changes without requiring re-discovery.

## Facts
- Search for pattern "status bar" under /Users/davec/.hermes returned 8 matches grouped across 6 files.
- /Users/davec/.hermes/memories/USER.md line 5: user davec (davec@mac.com), macOS; dislikes horizontal/cluttered status bars and prefers pop-up menus.
- /Users/davec/.hermes/skills/software-development/hermes-ui/SKILL.md lines 12-13: desktop status bar chips come from runtime plugins dropped in ~/.hermes/desktop-plugins/<id>/plugin.js, which is live-rescanned into the running app; TUI status bar uses a Python field in tui_gateway plus a segment in ui-tui, bundled via dist/entry.js which auto-rebuilds on next launch.
- /Users/davec/.hermes/skills/software-development/hermes-ui/references/desktop-plugins.md lines 28 and 45: status bar areas are statusBar.left and statusBar.right; render items become live chips via useStatusbarContributions while data-only items are plain StatusbarItem payloads; screencapture is blocked over SSH so verify the feed file contents and ask the user to look at the status bar.
- /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md line 348 documents a /statusbar CLI toggle command.
- /Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md line 304 and /Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-switcher-far-left.md line 32 mention a sidebar dialog mounted once and a bottom status bar containing StatusbarGatewaySwitcher.

## Concepts
- status bar
- useStatusbarContributions
- StatusbarItem
- tui_gateway
- ui-tui
- desktop plugins
- Hermes UI
- StatusbarGatewaySwitcher

## Files
- `/Users/davec/.hermes/memories/USER.md`
- `/Users/davec/.hermes/skills/software-development/hermes-ui/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/hermes-ui/references/desktop-plugins.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/gateway-switcher-far-left.md`

_Importance: 3 · Confidence: 1_
