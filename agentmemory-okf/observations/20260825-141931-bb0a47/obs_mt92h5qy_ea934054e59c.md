---
type: CommandRun
title: Update Hermes develop profile base_url port 8083 to 8000
description: sed in-place edit of config.yaml, verified with grep
resource: agentmemory://observation/obs_mt92h5qy_ea934054e59c
tags: ["configuration edit", "sed in-place substitution", "base_url endpoint migration", "macOS BSD sed syntax", "Hermes profile config", "commandrun"]
timestamp: 2026-08-25T19:37:33.269068+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

Replaced all occurrences of the local endpoint 127.0.0.1:8083/v1 with 127.0.0.1:8000/v1 in the Hermes develop profile configuration. Verification confirms the primary base_url now points to port 8000 while a second base_url field is still unset.

## Facts
- Command: sed -i '' 's|127.0.0.1:8083/v1|127.0.0.1:8000/v1|g' /Users/davec/.hermes/profiles/develop/config.yaml
- Verification via grep base_url returned exit_code 0 with no error
- First base_url now reads http://127.0.0.1:8000/v1
- Second base_url entry remains an empty string ''
- BSD/macOS sed required the empty-string -i '' backup suffix argument

## Concepts
- configuration edit
- sed in-place substitution
- base_url endpoint migration
- macOS BSD sed syntax
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
