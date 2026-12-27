---
type: decision
title: Updated user memory entry for davec
description: Hermes gateway topology, Abacus project, slash-command and UI preferences
resource: agentmemory://observation/obs_mtdbb3tl_5e96111089fd
tags: ["user profile", "Hermes multi-gateway", "SSH key-auth", "mDNS ULA", "connections.json", "Abacus project", "slash commands", "UI preferences", "decision"]
timestamp: 2026-08-28T18:55:52.087088+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Replaced the user memory entry for davec with expanded network topology for the Hermes multi-gateway setup, Abacus project path, slash-command usage patterns, and UI preferences. Notably, pro.local's mDNS returns an unreachable ULA, so literal IPv4 must be used in connections.json. Slash command dispatch bugs are flagged as the primary issue to address.

## Facts
- User: davec (davec@mac.com), macOS
- Hermes multi-gateway: GUI/viewer on mini.local; SSH gateways pro.local (IPv4 192.168.88.128) and pve.local (10.1.2.1), davec key-auth
- pro.local mDNS returns an unreachable ULA; use literal IPv4 in connections.json
- Working on Abacus at /Volumes/AI/Abacus with abacus.ai account
- Heavy slash-command user: /optimize, /route, /classify; dispatch bugs are the real bug
- Patient and persistent; values tools that actually work
- Dislikes horizontal/cluttered status bars; prefers pop-up menus for gateway/profile switching
- Memory usage: 79% (1,098/1,375 chars), entry_count 3

## Concepts
- user profile
- Hermes multi-gateway
- SSH key-auth
- mDNS ULA
- connections.json
- Abacus project
- slash commands
- UI preferences

_Importance: 4 · Confidence: 1_
