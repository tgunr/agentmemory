---
type: discovery
title: Skill Definition: apple-notes
description: Capabilities and constraints for managing Apple Notes
resource: agentmemory://observation/obs_mu5uthgw_1dfb0d9d2367
tags: ["AppleScript", "osascript", "MCP (Model Context Protocol)", "RTFD (Rich Text Format Directory)", "API key management", "discovery"]
timestamp: 2026-09-17T18:19:35.215968+00:00
source: agentmemory
session_id: 20260917_115919_b3b8b6
importance: 7
confidence: 1
---
# Summary

Discovered the documentation for the apple-notes skill. It establishes that osascript is the required method for write operations and warns against using computer_use for editing due to high risk of incorrect input.

## Facts
- apple-mcp tool is read-only (search, list, create) and cannot edit or delete notes.
- Editing must be done via osascript (AppleScript) by modifying the 'body' (HTML) property; modifying 'plaintext' is a read-only operation that fails silently.
- The user stores API keys in a folder named "API Keys" within Apple Notes.
- computer_use is unreliable for editing due to lack of clickable indices and risk of contamination.
- apple-mcp create operations are subject to AppleEvent timeout errors (-2700).

## Concepts
- AppleScript
- osascript
- MCP (Model Context Protocol)
- RTFD (Rich Text Format Directory)
- API key management

## Files
- `apple/apple-notes/SKILL.md`
- `references/osascript-templates.md`

_Importance: 7 · Confidence: 1_
