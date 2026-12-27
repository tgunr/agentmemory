---
type: CommandRun
title: gog command not found; himalaya located at /opt/homebrew/bin/himalaya
description: Terminal check for gws, gog, himalaya binaries then gog auth list
resource: agentmemory://observation/obs_mxvwy60a_7a1fe71ba799
tags: ["command not found", "PATH lookup", "CLI binary discovery", "commandrun"]
timestamp: 2026-12-20T14:00:20.456983+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The terminal command checked for the gws, gog, and himalaya binaries, then attempted to run `gog auth list`. Only himalaya was located at /opt/homebrew/bin/himalaya; gog was not installed or not on PATH, resulting in exit code 127. gws was also not located.

## Facts
- Command: which gws gog himalaya; gog auth list
- himalaya found at /opt/homebrew/bin/himalaya
- gog not found on PATH (exit code 127)
- gws not found (not present in output)
- Hint: verify with `which gog`; install it or use absolute path

## Concepts
- command not found
- PATH lookup
- CLI binary discovery

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
