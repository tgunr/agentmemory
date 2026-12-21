---
type: file_edit
title: Blocked Hermes config base_url change (8080 to 8000)
description: Patch to /Users/davec/.hermes/config.yaml refused by safety guard
resource: agentmemory://observation/obs_mt92ovg2_a41d924d4eab
tags: ["Hermes config", "base_url", "security-sensitive configuration guard", "localhost API endpoint", "file_edit"]
timestamp: 2026-08-25T19:43:33.168153+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

An agent tried to repoint the Hermes API base_url from localhost:8080 to localhost:8000, but the patch was blocked by a guard protecting security-sensitive configuration files. The change requires manual editing of the config file or the hermes config CLI, so the setting remains at 8080.

## Facts
- Attempted patch changed base_url from http://127.0.0.1:8080/v1 to http://127.0.0.1:8000/v1 in /Users/davec/.hermes/config.yaml
- Tool returned error: "Refusing to write to Hermes config file: /Users/davec/.hermes/config.yaml"
- Agent cannot modify security-sensitive configuration; must edit ~/.hermes/config.yaml directly or use 'hermes config' instead

## Concepts
- Hermes config
- base_url
- security-sensitive configuration guard
- localhost API endpoint

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
