---
type: CommandRun
title: Listed Hermes skills directories in two locations
description: Python script enumerated ~/.hermes/skills and ~/.hermes/profiles/default/skills
resource: agentmemory://observation/obs_muldz057_b824081f51dd
tags: ["filesystem directory enumeration", "Hermes skills inventory", "Python pathlib", "commandrun"]
timestamp: 2026-09-28T15:12:18.040112+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 2
confidence: 1
---
# Summary

A Python script was executed to enumerate the contents of two Hermes skills directories. The main skills directory at ~/.hermes/skills contains a large collection of skill folders covering topics from AI agents to web development, while the profile-specific skills directory at ~/.hermes/profiles/default/skills only contains productivity and rare. This reveals the skill inventory available to the Hermes agent system.

## Facts
- Path /Users/davec/.hermes/skills exists and contains 62 entries including directories like agent-behavior, agents-sdk, apple, cloudflare, github, mcp, productivity, web, and many others
- Path /Users/davec/.hermes/profiles/default/skills exists and contains exactly two directories: productivity and rare
- The first directory also contains hidden files: .bundled_manifest, .curator_ledger.jsonl, .curator_state, .curator_suppressed, .usage.json, .usage.json.lock
- Command exit code was 0 with no errors

## Concepts
- filesystem directory enumeration
- Hermes skills inventory
- Python pathlib

## Files
- `/Users/davec/.hermes/skills`
- `/Users/davec/.hermes/profiles/default/skills`

_Importance: 2 · Confidence: 1_
