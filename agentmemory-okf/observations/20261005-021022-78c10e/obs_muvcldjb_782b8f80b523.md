---
type: CommandRun
title: Checked git core.autocrlf configuration levels
description: Ran in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muvcldjb_782b8f80b523
tags: ["git configuration", "core.autocrlf", "line ending normalization", "commandrun"]
timestamp: 2026-10-05T14:31:24.355865+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Ran git config commands to inspect core.autocrlf at system, global, and local levels. The global setting in ~/.gitconfig is "input", which converts CRLF to LF on checkout. The repository has no local override.

## Facts
- core.autocrlf is set to "input" in /Users/davec/.gitconfig (global scope)
- No local core.autocrlf is configured in the imgtagplus repository (exit code 1)
- Global config lookup succeeded with exit code 0

## Concepts
- git configuration
- core.autocrlf
- line ending normalization

## Files
- `/Users/davec/.gitconfig`
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 3 · Confidence: 1_
