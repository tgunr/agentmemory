---
type: CommandRun
title: Dry-run CP857 Turkish filename repair on remote server
description: Executed fix_cp857_names.py via SSH on 10.1.2.1:/beta/design/SEPERATORLER
resource: agentmemory://observation/obs_mw8dz27f_f41aae418afd
tags: ["CP857 encoding", "Turkish filename repair", "mojibake correction", "dry-run batch rename", "scp/ssh remote execution", "commandrun"]
timestamp: 2026-11-08T22:10:45.095767+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A dry-run batch rename script was transferred to remote server 10.1.2.1 and executed against /beta/design/SEPERATORLER to repair CP857-encoded Turkish filenames. The script planned 133 renames, skipped 5 files (4 with unrecoverable lost bytes, 1 with non-reversible encoding), and reported zero failures. Results were captured locally for review before any actual changes are applied.

## Facts
- Copied ~/.hermes/cache/scratch/fix_cp857_names.py to root@10.1.2.1:/tmp/ via scp
- Ran python3 /tmp/fix_cp857_names.py /beta/design/SEPERATORLER on remote host 10.1.2.1
- mode=DRY-RUN planned/applied=133 skipped=5 failed=0
- 4 SKIPs due to replacement character (original byte lost); 1 SKIP due to non-reversible charmap encoding (\u017a)
- 133 RENAME entries show mojibake fixed (e.g., Seperat”r → Seperatör, €er‡evelik → Çerçevelik)
- Output saved to /tmp/cp857-preview2.txt (139 lines); command exit code RC=0

## Concepts
- CP857 encoding
- Turkish filename repair
- mojibake correction
- dry-run batch rename
- scp/ssh remote execution

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`
- `/tmp/fix_cp857_names.py`
- `/tmp/cp857-preview2.txt`
- `/beta/design/SEPERATORLER`

_Importance: 5 · Confidence: 1_
