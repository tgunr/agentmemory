---
type: Error
title: Memory replace failed: missing content field
description: User profile update for davec (Hermes/Abacus config)
resource: agentmemory://observation/obs_mtdbascf_7e5551659002
tags: ["memory tool", "Hermes multi-gateway", "slash command dispatch", "connections.json", "error"]
timestamp: 2026-08-28T18:55:37.213210+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A memory replace operation targeting the user profile failed because the memory tool requires a content field for replace actions. The failed update contained detailed Hermes multi-gateway configuration, Abacus project paths, slash command usage patterns, and UI preferences for user davec. This highlights both the user's technical setup and a schema constraint in the memory tool.

## Facts
- User: davec (davec@mac.com), macOS, working on Abacus at /Volumes/AI/Abacus with abacus.ai account
- Hermes multi-gateway: GUI/viewer on mini.local; SSH gateways pro.local (IPv4 192.168.88.128) and pve.local (10.1.2.1), user davec key-auth
- pro.local mDNS returns unreachable ULA; literal IPv4 required in connections.json
- Heavy Hermes slash command use (/optimize, /route, /classify); dispatch bugs identified as core issue
- Memory replace action failed: error "content is required for 'replace' action", success false

## Concepts
- memory tool
- Hermes multi-gateway
- slash command dispatch
- connections.json

## Files
- `/Volumes/AI/Abacus`

_Importance: 5 · Confidence: 1_
