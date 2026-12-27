---
type: CommandRun
title: reddit_demo.py fails with FileNotFoundError on items.jsonl
description: Terminal command exited with code 1 after missing output file
resource: agentmemory://observation/obs_mxw28l18_09c96a3d5c8c
tags: ["Python script execution", "FileNotFoundError", "pathlib", "JSONL output", "commandrun"]
timestamp: 2026-12-20T16:28:24.572142+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

The terminal command executed /tmp/reddit_demo.py, which completed both dry-run and real-run phases for the reddit-lasercutting source successfully (writing 1 item in the real run). However, the script then failed with FileNotFoundError when trying to print items.jsonl from /tmp/reddit-demo/out/items.jsonl, causing exit code 1.

## Facts
- Command: cd /home/davec/.hermes/kanban/workspaces/t_c9a13b5c && python3 /tmp/reddit_demo.py 2>&1
- Dry run succeeded: reddit-lasercutting fetched=3 matched=1 new=1 written=0; reddit-disabled skipped
- Real run succeeded: reddit-lasercutting fetched=3 matched=1 new=1 written=1
- Script crashed at line 154 reading /tmp/reddit-demo/out/items.jsonl; FileNotFoundError [Errno 2]
- Exit code 1, status error, duration 723ms

## Concepts
- Python script execution
- FileNotFoundError
- pathlib
- JSONL output

## Files
- `/tmp/reddit_demo.py`
- `/tmp/reddit-demo/out/items.jsonl`
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c`

_Importance: 5 · Confidence: 1_
