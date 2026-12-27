---
type: CommandRun
title: Grep kilo-auto models and providers in OpenWarp settings
description: Searched /Users/davec/.openwarp/settings.toml for model IDs and provider metadata
resource: agentmemory://observation/obs_mucjwqs2_e4e6b5fd2989
tags: ["TOML configuration parsing", "provider/model configuration", "grep text search", "OpenWarp settings", "commandrun"]
timestamp: 2026-09-22T10:48:34.700534+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Ran a composite grep command to inventory kilo-auto model IDs and provider names/IDs in the OpenWarp settings TOML file. The output reveals 5 kilo-auto model variants and 3 configured providers, with the Kilo provider entry showing trailing whitespace in its name field.

## Facts
- Command ran 5 grep operations on /Users/davec/.openwarp/settings.toml with exit code 0
- 5 kilo-auto model entries found: balanced (line 78), free (88), frontier (98), small (108), efficient (3788)
- Provider names found: Kilo (line 4618, trailing whitespace), OLLAMA (4715), Ollama Cloud (5202)
- Provider IDs: empty at line 72, UUID 7d81511e-0ab9-4bfc-aad2-e2d9154e9581 at line 4623, UUID 18db618c-f0b9-4467-84af-9559ab2ae586 at line 4720

## Concepts
- TOML configuration parsing
- provider/model configuration
- grep text search
- OpenWarp settings

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
