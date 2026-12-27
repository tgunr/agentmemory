---
type: Error
title: Memory replace action failed: missing content
description: Tool: memory, action: replace, target: user
resource: agentmemory://observation/obs_mtdb4bir_c4c6818f4911
tags: ["memory replacement", "user profile preferences", "Hermes desktop app development", "slash command dispatch", "error"]
timestamp: 2026-08-28T18:50:35.473275+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A memory replace operation for the user profile failed because the tool requires a content field that was not provided. The attempted update would have significantly expanded user context, adding Hermes desktop app live-patching details, gateway IP topology, screen-share verification expectations, and UI taste preferences, while removing Abacus project references. The error means none of these changes were applied.

## Facts
- Tool memory called with action "replace" returned error: "content is required for 'replace' action."
- success field was false; no content was updated
- Requested new_text included user preferences on skill naming, Hermes app development (0.17.0 dev on mini.local), network topology (mini.local 192.168.88.7, pro.local 192.168.88.128, pve 10.1.2.1), UI taste (pop-ups over horizontal bars), and slash command dispatch expectations
- Old text referenced Abacus project at /Volumes/AI/Abacus and abacus.ai account, which was removed in the replacement attempt

## Concepts
- memory replacement
- user profile preferences
- Hermes desktop app development
- slash command dispatch

## Files
- `/Volumes/alpha/private/AI/`
- `/Volumes/AI/Abacus`

_Importance: 5 · Confidence: 1_
