---
type: Observation
title: Created apple-notes skill for Apple Notes editing via osascript
description: skill_manage action=create category=apple name=apple-notes
resource: agentmemory://observation/obs_mt2xrtni_9ce7d3862985
tags: ["Apple Notes editing", "osascript", "AppleScript", "apple-mcp read-only", "RTFD body property", "API key management", "observation"]
timestamp: 2026-08-21T12:39:15.674822+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

A new Hermes skill named apple-notes was created in the apple category. It documents how to read and edit Apple Notes, emphasizing that apple-mcp is read-only and writes must use osascript editing the HTML body property, not the read-only plaintext property. A dangling-reference lint warning flags a missing references/osascript-templates.md file.

## Facts
- Skill 'apple-notes' created successfully at path apple/apple-notes
- Skill markdown located at /Users/davec/.hermes/skills/apple/apple-notes/SKILL.md
- apple-mcp notes tool is read-only (search/list/create); writes require osascript AppleScript
- Critical: Notes RTFD plaintext property is read-only; must edit HTML body property instead
- Lint warning: references/osascript-templates.md is referenced but missing from skill directory
- Skill covers API key note management (folder "API Keys", synced with keys.zsh)

## Concepts
- Apple Notes editing
- osascript
- AppleScript
- apple-mcp read-only
- RTFD body property
- API key management

## Files
- `/Users/davec/.hermes/skills/apple/apple-notes/SKILL.md`
- `references/osascript-templates.md`

_Importance: 5 · Confidence: 1_
