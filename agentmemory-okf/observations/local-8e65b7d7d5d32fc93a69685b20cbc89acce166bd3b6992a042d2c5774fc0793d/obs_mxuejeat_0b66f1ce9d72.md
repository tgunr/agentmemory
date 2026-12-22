---
type: CommandRun
title: Remote PopClip extension check via SSH on pro.local
description: Diagnostic command counted extensions and searched for Hermes in PopClip plist and logs
resource: agentmemory://observation/obs_mxuejeat_0b66f1ce9d72
tags: ["PopClip extensions", "macOS plist diagnostics", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-19T12:37:12.101554+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH command was run against pro.local to inspect PopClip extensions. It confirmed 3 extension identifiers are present in the Extensions.plist, found no Hermes-specific extension entry or related log warnings/errors in the last 3 minutes, and exited cleanly.

## Facts
- SSH command executed on pro.local with a 60-second timeout
- grep -c "Extension Identifier" returned 3 matches in ~/Library/Application Support/PopClip/Extensions/Extensions.plist
- grep -A4 -B1 "Hermes" on the plist produced no visible match output beyond the count
- log show --last 3m for PopClip process filtered for hermes|extension|error|warn returned no matching entries
- Command completed with exit code 0, no error, duration 3599 ms

## Concepts
- PopClip extensions
- macOS plist diagnostics
- SSH remote command execution

## Files
- `~/Library/Application Support/PopClip/Extensions/Extensions.plist`

_Importance: 4 · Confidence: 1_
