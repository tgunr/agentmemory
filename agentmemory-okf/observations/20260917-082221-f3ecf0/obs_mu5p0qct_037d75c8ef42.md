---
type: discovery
title: Available Apple macOS skills list
description: skills_list category=apple returned 8 skills and a hint to use skill_view(name) for details
resource: agentmemory://observation/obs_mu5p0qct_037d75c8ef42
tags: ["Apple macOS skills", "Apple Mail", "Apple Notes osascript", "BetterTouchTool automation", "macOS computer use", "PopClip extensions", "Xcode ACP agent integration", "Xcode Intelligence providers", "discovery"]
timestamp: 2026-09-17T15:37:15.627124+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The skills_list tool returned the catalog of Apple-category skills available to the agent. These cover Mail and Notes automation, desktop automation, PopClip extension building, and Xcode agent or model integration. The output indicates that skill_view(name) should be used to retrieve full skill content and linked files.

## Facts
- skills_list with category=apple succeeded; it returned 8 skills in the apple category and the hint to call skill_view(name) for full content, tags, and linked files.
- apple-mail: search or read Apple Mail messages on disk.
- apple-notes: edit Apple Notes via osascript; apple-mcp is read-only.
- bettertouchtool: BetterTouchTool desktop automation covering MCP server interaction, AI assistant configuration, trigger/action management, background computer use, and BTT data file locations.
- macos-computer-use: drive the macOS desktop in the background with screenshots, mouse, keyboard, scroll, and drag without stealing the user's cursor, keyboard focus, or Space; load it whenever the computer_use tool is available.
- macos-integrations: Apple/macOS local integrations include iMessage/SMS, Notes, Reminders, and FindMy device tracking; macos-launchd covers background services and computer-use covers desktop automation.
- popclip-extensions: build PopClip snippet extensions that shell out to a CLI such as Hermes Agent; covers Config.plist format, XML double-ampersand escaping gotcha, minimal-env binary resolution, and verification with plutil plus POPCLIP_TEXT simulation.
- xcode-agent-integration: wire third-party coding agents including Kilo, Claude, Codex, Gemini, and OpenCode into Xcode 27 through either the in-IDE ACP Add Agent panel or the external MCP bridge using xcrun mcpbridge; includes the acp argument requirement, the 0 tools until a project is open trap, the Get Codex to start conversation fallback diagnosis, and a re-runnable MCP verification probe.
- xcode-intelligence-providers: configure Xcode 27 Intelligence Chat Providers, the model selector for the built-in coding assistant with inline completion and Intelligence chat, not the ACP agent panel; supports wiring a local Ollama model and OpenAI-compatible cloud providers such as Gemini or OpenAI by editing ~/Library/Preferences/com.apple.dt.Xcode.plist directly; distinct from xcode-agent-integration and xcode-agents.

## Concepts
- Apple macOS skills
- Apple Mail
- Apple Notes osascript
- BetterTouchTool automation
- macOS computer use
- PopClip extensions
- Xcode ACP agent integration
- Xcode Intelligence providers
- Ollama local models
- MCP bridge

## Files
- `~/Library/Preferences/com.apple.dt.Xcode.plist`

_Importance: 2 · Confidence: 1_
