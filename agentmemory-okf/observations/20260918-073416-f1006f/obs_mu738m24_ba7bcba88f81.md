---
type: CommandRun
title: List first five entries in ~/.hermes/skills
description: Python one-liner via terminal directory listing
resource: agentmemory://observation/obs_mu738m24_ba7bcba88f81
tags: ["directory listing", "Python os module", "skills directory", "commandrun"]
timestamp: 2026-09-18T15:03:04.106047+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A terminal command used Python's os module to list the first five entries in the ~/.hermes/skills directory. The output shows skill folders (apple, research, sandbox-migrate-to-next, cloudflare-one-migrations) and a hidden ledger file (.curator_ledger.jsonl), confirming the skills directory is populated.

## Facts
- Command: python3 -c "import os; b=os.path.expanduser('~/.hermes/skills'); print([d for d in os.listdir(b)][:5])); echo DONE"
- Output entries: .curator_ledger.jsonl, apple, research, sandbox-migrate-to-next, cloudflare-one-migrations
- Exit code 0, command completed successfully with DONE printed

## Concepts
- directory listing
- Python os module
- skills directory

## Files
- `~/.hermes/skills`

_Importance: 2 · Confidence: 1_
