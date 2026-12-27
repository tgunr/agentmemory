---
type: decision
title: User chose symlink-based single source of truth for quick_commands across 10 profiles
description: Clarified intent after /classify, /route, /optimize were confirmed identical in all configs
resource: agentmemory://observation/obs_mtf7l4hi_a94b247e56ce
tags: ["quick_commands config sync", "symlinking configs", "config drift prevention", "Hermes profiles", "single source of truth", "decision"]
timestamp: 2026-08-30T02:47:13.395476+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 7
confidence: 1
---
# Summary

A clarification call resolved ambiguity about why all 10 configs had identical quick_commands. The user wants a durable single source of truth so editing once propagates everywhere, and selected symlinking each profile's quick_commands to the root config.yaml while preserving the existing standalone profile layout.

## Facts
- /classify, /route, and /optimize commands are already present and identical in all 10 configs: root plus ai, cc, default, develop, ollama, personal, ranch, shop, systems
- User clarified goal is to PREVENT future drift, not resync existing entries
- User chose Symlink all profile quick_commands sections to root config.yaml as the approach
- User rejected keeping profiles independent without symlink and rejected relying on Hermes load_config layering (code change out of scope)

## Concepts
- quick_commands config sync
- symlinking configs
- config drift prevention
- Hermes profiles
- single source of truth

## Files
- `config.yaml`

_Importance: 7 · Confidence: 1_
