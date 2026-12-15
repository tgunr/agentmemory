---
type: discovery
title: Skill Discovery: apple-notes
description: Capability documentation for interacting with Apple Notes
resource: agentmemory://observation/obs_muevxudy_43c4c8dac2c3
tags: ["AppleScript", "osascript", "MCP (Model Context Protocol)", "RTFD", "Apple Event timeouts", "discovery"]
timestamp: 2026-09-24T02:00:53.778100+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260923_210032
importance: 7
confidence: 1
---
# Summary

Discovered the `apple-notes` skill which outlines how to manage Apple Notes. It establishes a critical distinction between the read-only MCP tool and the required AppleScript method for writing/editing content to avoid silent failures or UI contamination.

## Facts
- The `apple-mcp` tool is read-only (search, list, create).
- Editing/deleting notes requires using `osascript` (AppleScript).
- To edit a note, one MUST modify the `body` (HTML) property; setting `plaintext` is read-only and fails silently.
- `computer_use` is unreliable for editing Notes due to SOM tree limitations; use `osascript` instead.
- Users often keep stale duplicate notes (e.g., "HuggingFace Token" vs "HUGGINGFACE_TOKENS").
- Verify HuggingFace tokens using `curl` against `https://huggingface.co/api/whoami-v2`.

## Concepts
- AppleScript
- osascript
- MCP (Model Context Protocol)
- RTFD
- Apple Event timeouts

## Files
- `apple/apple-notes/SKILL.md`
- `references/osascript-templates.md`

_Importance: 7 · Confidence: 1_
