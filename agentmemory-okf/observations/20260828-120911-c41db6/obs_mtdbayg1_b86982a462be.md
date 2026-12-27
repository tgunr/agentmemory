---
type: Error
title: Memory replace rejected: exceeds character limit
description: User profile update for davec failed at 1,415/1,375 chars
resource: agentmemory://observation/obs_mtdbayg1_b86982a462be
tags: ["memory management", "character limit", "user profile", "Hermes multi-gateway", "mDNS", "Abacus project", "error"]
timestamp: 2026-08-28T18:55:45.117990+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A memory replace action attempted to update user davec's profile with Hermes network topology, Abacus project details, and UI preferences, but was rejected because the replacement would exceed the 1,375 character memory limit (projected 1,415 chars). The system requires shortening the new content or removing other stale entries before retrying.

## Facts
- Memory replace action for user target was rejected by the system
- New content would be 1,415 chars, exceeding the 1,375 char limit
- Current memory usage is 1,142/1,375 chars across 4 existing entries
- User: davec (davec@mac.com), macOS, working on Abacus project at /Volumes/AI/Abacus with abacus.ai account
- Hermes multi-gateway: GUI/viewer on mini.local; SSH gateways pro.local (IPv4 192.168.88.128) + pve.local (10.1.2.1), user davec key-auth
- pro.local mDNS returns unreachable ULA; literal IPv4 must be used in connections.json
- Heavy Hermes slash command use (/optimize, /route, /classify); dispatch bugs are the primary issue
- UI preference: dislikes horizontal/cluttered status bars, prefers pop-up menus for gateway/profile switching

## Concepts
- memory management
- character limit
- user profile
- Hermes multi-gateway
- mDNS
- Abacus project

## Files
- `/Volumes/AI/Abacus`

_Importance: 3 · Confidence: 1_
