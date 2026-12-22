---
type: CommandRun
title: Audited pip freeze file for dependency conflicts
description: Inspected ~/python-backup-20261002/freeze-3.13-3.13.2.txt via terminal
resource: agentmemory://observation/obs_muqn7pxj_6478e8ca2149
tags: ["dependency audit", "pip freeze", "version conflict", "editable install", "commandrun"]
timestamp: 2026-10-02T07:29:52.133583+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A terminal script audited a Python requirements freeze file to check total line count, editable/git installs, known conflict pairs, and odd characters. It surfaced an editable hermes-agent install from a specific GitHub commit and identified a likely version conflict between mcp 2.0.0 and mcp-client-for-ollama 0.18.1, which may require mcp 1.x.

## Facts
- Freeze file contains 280 total lines
- Line 67: editable git entry -e git+https://github.com/NousResearch/hermes-agent.git@15ad5abfd9630a6778b3f2d56ab63dddaccc76df#egg=hermes_agent&subdirectory=../../hermes-agent
- Pinned packages found: matrix-client==0.4.0, mcp==2.0.0, mcp-client-for-ollama==0.18.1, rich==14.3.3, urllib3==2.7.0
- mcp-types==2.0.0 also present
- Potential conflict: mcp 2.x installed while mcp-client-for-ollama 0.18.1 may expect mcp 1.x
- No entries with spaces or odd parsing-breaking characters found

## Concepts
- dependency audit
- pip freeze
- version conflict
- editable install

## Files
- `~/python-backup-20261002/freeze-3.13-3.13.2.txt`

_Importance: 5 · Confidence: 1_
