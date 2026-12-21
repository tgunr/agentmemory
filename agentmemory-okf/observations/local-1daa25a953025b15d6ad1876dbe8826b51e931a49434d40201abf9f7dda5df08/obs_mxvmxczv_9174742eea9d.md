---
type: CommandRun
title: nightly.log check shows am_to_basic_memory.py timeout fetching /agentmemory/sessions
description: Cron job df2ba22a5941 inspecting /home/davec/data/okf/nightly.log and port 3111
resource: agentmemory://observation/obs_mxvmxczv_9174742eea9d
tags: ["agentmemory HTTP API", "cron nightly index job", "TimeoutError in urllib.request", "idempotent skip counts", "OKF bundle generation", "port 3111 listener", "commandrun"]
timestamp: 2026-12-20T09:19:46.699623+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 6
confidence: 1
---
# Summary

A cron task inspected nightly.log in /home/davec/data/okf and found indexing counts largely idempotent skips with 0 failed entries in the JSON block, but the tail of the log shows the am_to_basic_memory.py script crashing with a TimeoutError while calling the agentmemory /agentmemory/sessions endpoint on port 3111, which is up (http pid 2060549). Because bundle docs written was 0 and the indexer was started detached as pid 384485, the index/backup pipeline may be stalled or failing silently. The misleading exit_code 0 from the shell fallback makes the status appear ok despite the traceback.

## Facts
- nightly.log line 41 reports: written: 590 | skipped (idempotent): 9408 | no-content: 0
- nightly.log line 53 reports: indexing skipped (HERMES_OKF_NO_INDEX=1)
- nightly.log line 56 reports: written: 0 | skipped (idempotent): 9998 | no-content: 0
- nightly.log JSON block lines 79-81 reports: indexed: 832, skipped: 641, failed: 0
- Last 40 lines include "bundle docs written: 0 -> /home/davec/data/okf/bundle" and "indexer started detached (pid 384485)"
- Traceback in /home/davec/.hermes/scripts/am_to_basic_memory.py: line 235 sys.exit(main()), line 170 main() called _get("/agentmemory/sessions", secret), line 55 _get used urllib.request.urlopen with timeout=60, ending in TimeoutError: timed out; exit=1
- Port 3111 is listening on 0.0.0.0:3111 owned by process "http" pid 2060549 fd 15, so the memory API endpoint was reachable but the request timed out
- Tool reported exit_code 0 but that came from the || fallback echo, not the underlying command; the hint warns exit_code 0 here is misleading and output contains failure indicators

## Concepts
- agentmemory HTTP API
- cron nightly index job
- TimeoutError in urllib.request
- idempotent skip counts
- OKF bundle generation
- port 3111 listener

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 6 · Confidence: 1_
