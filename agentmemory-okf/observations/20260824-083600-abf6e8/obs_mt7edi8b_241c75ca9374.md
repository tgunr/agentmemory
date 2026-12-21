---
type: Error
title: Memory batch rejected: 4,192/4,096 char limit exceeded
description: Attempted replace of Mac-mini host entry plus removal of stale email-triage cron note
resource: agentmemory://observation/obs_mt7edi8b_241c75ca9374
tags: ["memory character limit", "batch memory edit failure", "Hermes agent host separation", "computer-use install", "Mac TCC file permissions", "APFS volume write restrictions", "email triage cron", "himalaya / Gmail API", "error"]
timestamp: 2026-08-24T15:35:05.866164+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 5
confidence: 1
---
# Summary

The memory tool rejected a two-operation batch because the resulting store would exceed the 4,096-character limit by 96 characters. The batch was meant to sharpen the host-topology note (agent runtime on mini.local vs. GUI viewer on pro.local) and delete a now-obsolete email-triage cron entry. The operator must free additional space in the same batch before the corrected facts can be persisted.

## Facts
- Memory tool batch (1 replace + 1 remove) failed: would be 4,192/4,096 chars — 96 chars over limit.
- Retry requires shortening or removing more entries in the SAME batch before applying.
- Intended replace clarifies host split: Mac mini (AGENT HOST 'mini.local', 32 GB unified RAM, zsh+conda(base)) runs the agent runtime — models, ~/.hermes, computer_use/cua-driver, MCP servers.
- Hermes GUI runs on a SEPARATE viewer Mac, pro.local; `hermes computer-use install` and computer_use dep fixes MUST run on mini.local — on pro.local they "succeed" but are a no-op for the agent.
- LOCAL APFS /Volumes/AI and /Volumes/work are not writable from SSH or scripted Terminal.app (only an interactive tab the user types into); writes to /Volumes/* are TCC-blocked from the SSH backend and scripted Terminal.app.
- Removed entry: email triage cron only had apple-mcp (GUI Mail.app) connected; himalaya/Gmail API headless absent, and apple-mcp fails on locked-screen cron — must wire himalaya/Gmail API first.

## Concepts
- memory character limit
- batch memory edit failure
- Hermes agent host separation
- computer-use install
- Mac TCC file permissions
- APFS volume write restrictions
- email triage cron
- himalaya / Gmail API
- apple-mcp Mail.app

## Files
- `~/.hermes`
- `/Volumes/AI`
- `/Volumes/work`

_Importance: 5 · Confidence: 1_
