---
type: CommandRun
title: Batch CP857-to-UTF8 filename repair via remote dry-run
description: Ran fix_cp857_names.py over SSH on root@10.1.2.1:/beta/design/SEPERATORLER
resource: agentmemory://observation/obs_mw8dxu5o_3ce59bf449a8
tags: ["CP857 Türkçe kod sayfası karakter düzeltmesi", "CP857 Turkish code page character repair", "mojibake filename normalization", "batch file rename", "SSH/SCP remote command execution", "commandrun"]
timestamp: 2026-11-08T22:09:48.009048+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A Python encoding-repair script was pushed to a remote Linux host and run in dry-run mode against a design folder containing filenames corrupted by CP857/Turkish code-page interpretation. The script planned 133 renames with zero failures, converting garbled byte sequences into proper UTF-8 Turkish characters such as ö, ü, ç, ş, ğ, and ı. The preview output confirms the intended renames before any actual filesystem changes are applied.

## Facts
- Copied ~/.hermes/cache/scratch/fix_cp857_names.py to remote host 10.1.2.1 via scp and executed with python3 over SSH
- Target directory: /beta/design/SEPERATORLER
- Command returned RC=0; mode=DRY-RUN with planned/applied=133, skipped=1474, failed=0
- Preview saved locally to /tmp/cp857-preview.txt; head and tail printed
- Renames fix Turkish CP857 mojibake: seperat”r → seperatör, k\x81ndekari → kündekari, Z\x98MLER → ZÖMLER, ‡oklu → çoklu
- Affected extensions include .dxf, .ai, .pdf, .cdr, .jpg across multiple subdirectories

## Concepts
- CP857 Türkçe kod sayfası karakter düzeltmesi
- CP857 Turkish code page character repair
- mojibake filename normalization
- batch file rename
- SSH/SCP remote command execution

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`
- `/tmp/cp857-preview.txt`
- `/beta/design/SEPERATORLER`

_Importance: 5 · Confidence: 1_
