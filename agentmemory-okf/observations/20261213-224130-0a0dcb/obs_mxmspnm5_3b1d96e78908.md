---
type: CommandRun
title: Searched for API key/JWT patterns in config files
description: grep for sk- and eyJh patterns plus kilo directory listing
resource: agentmemory://observation/obs_mxmspnm5_3b1d96e78908
tags: ["API key scanning", "JWT token detection", "configuration files", "auth credentials", "commandrun"]
timestamp: 2026-12-14T04:51:49.325118+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

A terminal command scanned configuration files for API key (sk-) and JWT (eyJh) patterns, discovering credential material in ~/.hermes/.env and ~/.hermes/config.yaml. It also listed the ~/.config/kilo directory, revealing kilo.jsonc and backup files, and confirmed ~/.kilo is a symlink. This matters for identifying where authentication secrets are stored on the system.

## Facts
- Command ran: grep -rn for 'sk-\|eyJh' in json/env/yaml/toml files under ~/.config/kilo, ~/.hermes/.env, ~/.hermes/config.yaml, ~/.kilo*
- Matches found: /Users/davec/.hermes/.env and /Users/davec/.hermes/config.yaml contain API key or JWT patterns
- ~/.config/kilo contains kilo.json, kilo.jsonc, and multiple kilo.jsonc backup files
- ~/.kilo is a symlink to .startup/.kilo
- Exit code 0, no error; duration 356ms

## Concepts
- API key scanning
- JWT token detection
- configuration files
- auth credentials

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.kilo`

_Importance: 5 · Confidence: 1_
