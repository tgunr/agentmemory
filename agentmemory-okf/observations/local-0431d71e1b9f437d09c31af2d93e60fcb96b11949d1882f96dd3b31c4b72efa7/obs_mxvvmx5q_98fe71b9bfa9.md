---
type: FileRead
title: User profile and preferences read from USER.md
description: Hermes agent user memory file for davec
resource: agentmemory://observation/obs_mxvvmx5q_98fe71b9bfa9
tags: ["user profile", "skill naming conventions", "Hermes multi-gateway", "Git patch stack", "slash commands", "fileread"]
timestamp: 2026-12-20T13:23:36.153121+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 5
confidence: 1
---
# Summary

Read the user memory file for davec, capturing skill naming conventions, network/gateway configuration, Git workflow, slash-command habits, and UI preferences. This profile informs how the Hermes agent should interact with the user and manage skills, gateways, and patches.

## Facts
- User prefers class-level/umbrella skill names (e.g., projects not cnc-projects); narrow only when domain is narrow
- User: davec (davec@mac.com), macOS; working on Abacus at /Volumes/AI/Abacus
- Hermes multi-gateway: viewer on mini.local; SSH pro.local (192.168.88.128) key-auth; pve 10.1.2.1 root only
- pro mDNS returns unreachable ULA; use literal IPv4 instead
- Heavy slash-command user (/optimize, /route, /classify); dispatch bugs are the real bug
- Git in ~/.hermes/hermes-agent: local main = upstream HEAD + personal commits; rebase.autoStash=true; origin unpushable via pre-push hook
- 3D printing via PrusaSlicer with STL modifications and epoxy molds/resin
- UI preference: dislikes horizontal/cluttered status bars; prefers pop-up menus for gateway/profile switching

## Concepts
- user profile
- skill naming conventions
- Hermes multi-gateway
- Git patch stack
- slash commands

## Files
- `/Users/davec/.hermes/profiles/desktop/memories/USER.md`

_Importance: 5 · Confidence: 1_
