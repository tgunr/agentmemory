---
type: file_edit
title: Fix mktemp template path and add cleanup trap in mirror-okf.sh
description: Patch applied to mirror-okf.sh
resource: agentmemory://observation/obs_mu70lpgt_8b1fbb46da6f
tags: ["mktemp template", "BSD mktemp", "temporary file cleanup", "shell script trap", "file_edit"]
timestamp: 2026-09-18T13:49:16.201847+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The patch modified mirror-okf.sh to remove .json extensions from mktemp templates because macOS/BSD mktemp does not substitute X's sitting mid-name in filenames, returning the literal path instead and causing EEXIST failures on subsequent runs once the file exists. A trap was added to remove the temporary MERGED and PAGE files on EXIT. This change resolved an issue that killed the 2026-09-18 run.

## Facts
- Path: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Changed MERGED mktemp template from /tmp/okf-export-merged-XXXXXX.json to /tmp/okf-export-merged-XXXXXX
- Changed PAGE mktemp template from /tmp/okf-export-page-XXXXXX.json to /tmp/okf-export-page-XXXXXX
- Added trap 'rm -f "$MERGED" "$PAGE"' EXIT for temporary file cleanup
- macOS/BSD mktemp requires trailing X's; mid-name X's return literal path causing EEXIST failures
- This fix addresses the failed 2026-09-18 run

## Concepts
- mktemp template
- BSD mktemp
- temporary file cleanup
- shell script trap

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
