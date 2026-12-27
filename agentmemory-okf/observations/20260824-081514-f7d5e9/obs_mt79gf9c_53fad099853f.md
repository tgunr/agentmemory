---
type: FileRead
title: Attempted to read tg27 profile config.yaml
description: File does not exist at expected path
resource: agentmemory://observation/obs_mt79gf9c_53fad099853f
tags: ["Hermes profile config", "missing file", "fileread"]
timestamp: 2026-08-24T13:17:23.901670+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 2
confidence: 1
---
# Summary

Attempted to read the config.yaml for the tg27 Hermes profile, but the file does not exist at the expected path. This indicates the profile directory may not have been created or the config file is located elsewhere.

## Facts
- Path requested: /Users/davec/.hermes/profiles/tg27/config.yaml
- Result: ENOENT, no such file or directory
- The tg27 profile directory or config.yaml is missing

## Concepts
- Hermes profile config
- missing file

## Files
- `/Users/davec/.hermes/profiles/tg27/config.yaml`

_Importance: 2 · Confidence: 1_
