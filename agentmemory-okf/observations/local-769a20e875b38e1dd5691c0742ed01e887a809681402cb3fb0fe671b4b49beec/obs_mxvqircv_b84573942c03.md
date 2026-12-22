---
type: CommandRun
title: Hermes directory inspection returned empty results
description: Terminal command checked ~/.hermes for quarantine and macos-disk-cleaner paths
resource: agentmemory://observation/obs_mxvqircv_b84573942c03
tags: ["terminal command", "directory search", "hermes", "macos-disk-cleaner", "commandrun"]
timestamp: 2026-12-20T11:00:23.934200+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to inspect Hermes-related directories, checking for a quarantine folder and any macOS disk cleaner directories. Both searches returned empty results, indicating neither the quarantine directory contains items nor were any macos-disk-cleaner directories found under ~/.hermes. This was likely a preliminary investigation or cleanup check with no files discovered.

## Facts
- Command: ls -la ~/.hermes/.hub/quarantine/ 2>/dev/null; echo "---"; find ~/.hermes -path '*macos-disk-cleaner*' -type d 2>/dev/null | head -20
- Output contained only "---", meaning both directory listing and find search returned no results
- Exit code: 0, no error reported
- No quarantine directory contents found under ~/.hermes/.hub/quarantine/
- No directories matching '*macos-disk-cleaner*' found under ~/.hermes

## Concepts
- terminal command
- directory search
- hermes
- macos-disk-cleaner

## Files
- `~/.hermes/.hub/quarantine/`
- `~/.hermes/`

_Importance: 2 · Confidence: 1_
