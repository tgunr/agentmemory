---
type: file_write
title: CP857 Turkish filename repair script written
description: Created fix_cp857_names.py in Hermes cache scratch directory
resource: agentmemory://observation/obs_mw8dxppi_4393b6fae912
tags: ["character encoding repair", "CP857", "CP1254", "Turkish filename repair", "file_write"]
timestamp: 2026-11-08T22:09:42.243519+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A Python repair utility was written to fix Turkish filesystem names corrupted by CP857 bytes misdecoded as CP1254. It scans a directory tree bottom-up, identifies candidate names via CP1254/CP857 corruption markers, converts them back, and either reports or applies renames while logging changes to a TSV file. It guards against unrecoverable replacement characters and existing target collisions.

## Facts
- Script path: /Users/davec/.hermes/cache/scratch/fix_cp857_names.py
- 3283 bytes written; lint status ok; verified true
- Repairs names where CP857 bytes were decoded as CP1254, using CP1254 signal characters and C1 control bytes (U+0080-U+009F) as corruption markers
- Skips names containing U+FFFD as unrecoverable; refuses to overwrite existing targets
- Walks bottom-up so directory renames are safe; runs dry-run unless --apply is passed
- Logs applied renames to /tmp/cp857-turkish-renames.tsv

## Concepts
- character encoding repair
- CP857
- CP1254
- Turkish filename repair

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 5 · Confidence: 1_
