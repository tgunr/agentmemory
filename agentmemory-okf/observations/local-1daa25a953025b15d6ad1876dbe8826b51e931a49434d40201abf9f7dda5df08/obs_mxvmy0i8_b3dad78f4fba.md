---
type: CommandRun
title: Nightly index check: 41 indexed, 1455 skipped, 0 failed
description: Post-tool terminal check of /home/davec/data/okf indexing state
resource: agentmemory://observation/obs_mxvmy0i8_b3dad78f4fba
tags: ["nightly indexing job", "file skip logic", "HTTP timeout", "indexed.json state file", "commandrun"]
timestamp: 2026-12-20T09:20:17.168963+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 4
confidence: 1
---
# Summary

A post-tool terminal check of the nightly indexing job in /home/davec/data/okf showed the index state covering 1496 total entries: 41 indexed, 1455 skipped, and 0 failed. The log included a urllib HTTP timeout on one request (exit=1 for that request), yet the overall command succeeded and indexed.json was last updated at 03:20 local time. This matters for monitoring whether the skips are expected and whether the network timeout affects index completeness.

## Facts
- Command run: cd /home/davec/data/okf && tail -25 nightly.log; echo "--- state size ---"; stat -c '%y %s' indexed.json (timeout 30s)
- Indexing stats from nightly.log: indexed 41, skipped 1455, failed 0, total 1496
- indexed.json mtime: 2026-12-20 03:20:03.636665618 -0600, size 156026 bytes
- Log tail contained a urllib HTTP TimeoutError (timed out) with exit=1 for that request, but the overall command exited 0 with status ok

## Concepts
- nightly indexing job
- file skip logic
- HTTP timeout
- indexed.json state file

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/data/okf/indexed.json`

_Importance: 4 · Confidence: 1_
