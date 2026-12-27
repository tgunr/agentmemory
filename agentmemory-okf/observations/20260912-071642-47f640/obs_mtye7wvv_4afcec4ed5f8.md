---
type: CommandRun
title: Searched snapshot files for hermes.desktop.lastSessionId pattern
description: Ran Python regex scan in /tmp/hermes-ls-snapshot
resource: agentmemory://observation/obs_mtye7wvv_4afcec4ed5f8
tags: ["binary pattern search", "manifest file scanning", "hermes.desktop.lastSessionId", "commandrun"]
timestamp: 2026-09-12T13:00:31.671416+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A Python script scanned files in /tmp/hermes-ls-snapshot for references to hermes.desktop.lastSessionId and found three occurrences in MANIFEST-000001, including two references to the default profile. The scan completed successfully.

## Facts
- Command searched all files in /tmp/hermes-ls-snapshot for binary pattern hermes.desktop.lastSessionId[^\\x00-\\x1f]{0,120}
- Found 3 matches in MANIFEST-000001: hermes.desktop.lastSessionId, hermes.desktop.lastSessionId.profile.default (x2)
- Exit code 0, no errors

## Concepts
- binary pattern search
- manifest file scanning
- hermes.desktop.lastSessionId

## Files
- `/tmp/hermes-ls-snapshot/MANIFEST-000001`

_Importance: 3 · Confidence: 1_
