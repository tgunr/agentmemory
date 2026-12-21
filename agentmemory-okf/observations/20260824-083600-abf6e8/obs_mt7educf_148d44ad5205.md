---
type: decision
title: Memory update: Hermes 2-Mac topology, dropped email triage note
description: Consolidated agent-runtime host mapping; memory now at 97% capacity
resource: agentmemory://observation/obs_mt7educf_148d44ad5205
tags: ["Hermes agent runtime topology", "multi-machine host mapping", "computer_use / computer-use install", "MCP servers", "APFS volume permissions", "TCC blocking of SSH/scripted terminals", "memory store capacity management", "decision"]
timestamp: 2026-08-24T15:35:21.563229+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 6
confidence: 1
---
# Summary

The agent edited its persistent memory store with two operations: an outdated email-triage observation was removed and the Mac mini host note was rewritten as a clearer two-machine Hermes topology distinguishing the viewer (pro.local) from the actual agent runtime (mini.local). This captures a critical operational rule — computer-use installs must target mini.local, and local APFS volumes are only writable from an interactive terminal session. Memory is now near capacity at 97%, so future additions will require pruning.

## Facts
- Removed stale memory: "Email triage cron: only apple-mcp (GUI Mail.app) connected; himalaya/Gmail API headless absent. apple-mcp fails on locked-screen cron — wire himalaya/Gmail API first."
- Replaced Mac mini entry with consolidated "Hermes 2-Mac topology": viewer=pro.local; AGENT RUNTIME (models, ~/.hermes, cua-driver, MCP servers)=mini.local (32GB, zsh+conda)
- computer_use / `hermes computer-use install` fixes MUST run on MINI; running on pro 'succeeds' but is a no-op for the agent
- LOCAL APFS /Volumes/AI and /Volumes/work are only writable from an INTERACTIVE tab the user types into — not from SSH or scripted Terminal.app (TCC-blocked)
- Memory store after update: 97% usage (3,997/4,096 chars), 13 entries

## Concepts
- Hermes agent runtime topology
- multi-machine host mapping
- computer_use / computer-use install
- MCP servers
- APFS volume permissions
- TCC blocking of SSH/scripted terminals
- memory store capacity management

_Importance: 6 · Confidence: 1_
