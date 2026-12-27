---
type: Error
title: Memory profile update failed: missing content parameter
description: memory tool replace action rejected due to absent 'content' field
resource: agentmemory://observation/obs_msaxw8xo_ab48042370b8
tags: ["Hermes profiles", "memory tool", "~/.hermes/profiles", "error"]
timestamp: 2026-08-01T22:25:09.177361+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A memory replace operation attempted to correct the Hermes profile inventory by removing the nonexistent `cnc` entry and listing the accurate set of 9 profiles, but failed because the replace action requires a 'content' parameter that was missing. The confirmed profile set excludes `cnc` and includes `pveroot` instead.

## Facts
- 9 Hermes profiles exist on-disk under ~/.hermes/profiles/
- Profile names: ai (hermes-agent dev), cc (Carlton Crafted business), default, develop, ollama, personal, pveroot, ranch, shop
- No `cnc` profile exists and must not be invented
- Memory replace action requires a 'content' parameter; none was supplied
- Operation returned error: "content is required for 'replace' action." with success: false

## Concepts
- Hermes profiles
- memory tool
- ~/.hermes/profiles

## Files
- `~/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
