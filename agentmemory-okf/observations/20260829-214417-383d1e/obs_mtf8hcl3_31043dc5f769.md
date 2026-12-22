---
type: file_edit
title: Updated SKILL.md description for Hermes slash command dispatch
description: Expanded scope to include missing autocomplete popover commands
resource: agentmemory://observation/obs_mtf8hcl3_31043dc5f769
tags: ["file patch", "skill manifest", "Hermes slash command dispatch", "autocomplete popover registration", "file_edit"]
timestamp: 2026-08-30T03:12:16.883664+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

The description field in the Hermes slash command dispatch skill manifest was broadened to cover both empty-argument dispatch bugs and commands that execute but do not appear in the autocomplete popover, noting possible causes such as a stale backend process or missing skill command registration.

## Facts
- Replaced description in /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Old description: \"Fix Hermes slash commands that run but receive empty args.\"
- New description: \"Fix Hermes slash commands: empty-arg dispatch bugs AND commands that run but are missing from the autocomplete popover (stale backend process or not registered as a skill command).\"
- Patch succeeded; lint skipped for .md files

## Concepts
- file patch
- skill manifest
- Hermes slash command dispatch
- autocomplete popover registration

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 3 · Confidence: 1_
