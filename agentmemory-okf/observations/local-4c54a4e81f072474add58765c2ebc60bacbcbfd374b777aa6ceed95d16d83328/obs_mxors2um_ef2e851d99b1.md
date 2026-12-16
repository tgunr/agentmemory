---
type: CommandRun
title: Terminal command failed with exit code 127
description: Attempting to locate gws and gog binaries
resource: agentmemory://observation/obs_mxors2um_ef2e851d99b1
tags: ["command not found", "PATH environment variable", "exit code 127", "commandrun"]
timestamp: 2026-12-15T14:01:15.118601+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 3
confidence: 1
---
# Summary

The user attempted to check for the existence of gws, gog, and himalaya binaries. While himalaya was located, the shell returned exit code 127, signifying that gws and gog are not installed or not in the current PATH.

## Facts
- Command executed: command -v gws gog himalaya; date; gog auth list 2>/dev/null
- Exit code 127 indicates command not found
- himalaya was found at /opt/homebrew/bin/himalaya
- gws and gog binaries are missing from the PATH

## Concepts
- command not found
- PATH environment variable
- exit code 127

_Importance: 3 · Confidence: 1_
