---
type: discovery
title: mktemp template bug leaves stale XXXXXX temp files in /tmp
description: mirror-okf.sh uses mktemp with .json suffix after XXXXXX placeholder
resource: agentmemory://observation/obs_mu70l6d1_9d91a2cf40d6
tags: ["mktemp", "temp file management", "shell scripting bug", "macOS TMPDIR", "discovery"]
timestamp: 2026-09-18T13:48:51.441851+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

Investigation of /tmp leftovers revealed that mirror-okf.sh creates temporary files using mktemp with a .json suffix after the XXXXXX placeholder, which prevents proper template substitution and leaves stale files with literal XXXXXX in their names. This includes a 142MB merged export file and an empty page file, indicating failed or abandoned exports. The bug is that mktemp does not replace XXXXXX when characters follow it in the template; the fix is to place the extension before XXXXXX or create the temp file without a suffix and rename it afterward.

## Facts
- Two stale files in /tmp have literal XXXXXX in names: okf-export-merged-XXXXXX.json (142,643,218 bytes) and okf-export-page-XXXXXX.json (0 bytes)
- TMPDIR is /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/ on macOS
- mktemp -t okf-test-XXXXXX.json produces okf-test-XXXXXX.json.<random>, with random chars appended after the suffix instead of replacing XXXXXX
- mktemp /tmp/okf-test-XXXXXX.json produces /tmp/okf-test-XXXXXX.json with XXXXXX unreplaced
- Script /Volumes/AI/agentmemory-hooks/mirror-okf.sh lines 25-26 uses the broken pattern: mktemp /tmp/okf-export-merged-XXXXXX.json and mktemp /tmp/okf-export-page-XXXXXX.json
- mktemp requires XXXXXX at the end of the template with no suffix after it for proper substitution

## Concepts
- mktemp
- temp file management
- shell scripting bug
- macOS TMPDIR

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/tmp/okf-export-merged-XXXXXX.json`
- `/tmp/okf-export-page-XXXXXX.json`

_Importance: 6 · Confidence: 1_
