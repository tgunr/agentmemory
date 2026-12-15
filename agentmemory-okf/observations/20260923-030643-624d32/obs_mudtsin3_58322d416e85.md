---
type: CommandRun
title: Attempt to list hermes tools
description: Running hermes tools via pipe
resource: agentmemory://observation/obs_mudtsin3_58322d416e85
tags: ["interactive terminal requirement", "non-interactive subprocess", "hermes tools", "commandrun"]
timestamp: 2026-09-23T08:12:59.869416+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 2
confidence: 0.9
---
# Summary

The user attempted to inspect available hermes tools by piping the command output to head. The command failed because the tool detects non-interactive environments and refuses to run through a pipe.

## Facts
- 'hermes tools' command failed because it requires an interactive terminal
- Piping output to 'head -60' triggered the error

## Concepts
- interactive terminal requirement
- non-interactive subprocess
- hermes tools

_Importance: 2 · Confidence: 0.9_
