---
type: file_write
title: Create Apple Notes osascript templates
description: Documentation of working AppleScript patterns for note manipulation
resource: agentmemory://observation/obs_mt2xtco4_f78def3d0830
tags: ["osascript", "AppleScript", "Apple Notes automation", "RTFD notes", "HTML body manipulation", "file_write"]
timestamp: 2026-08-21T12:40:26.975744+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

The agent documented verified AppleScript templates for interacting with Apple Notes via osascript. This serves as a reference to overcome the limitations of the read-only MCP tool and prevent UI-based editing errors.

## Facts
- Apple Notes `plaintext` property is read-only on RTFD notes; must use `body` (HTML) for edits.
- `apple-mcp` notes tool is limited to search/list/create and cannot edit or delete.
- `osascript` is preferred over UI-based `computer_use` to avoid accidental note contamination.
- Provided templates for exact name replacement, substring debugging, and HuggingFace token validation.

## Concepts
- osascript
- AppleScript
- Apple Notes automation
- RTFD notes
- HTML body manipulation

## Files
- `/Users/davec/.hermes/skills/apple/apple-notes/references/osascript-templates.md`

_Importance: 5 · Confidence: 1_
