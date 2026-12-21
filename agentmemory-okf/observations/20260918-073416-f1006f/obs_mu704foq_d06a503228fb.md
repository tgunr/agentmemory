---
type: FileRead
title: Mirror AgentMemory into OKF bundle via paginated export
description: Nightly Hermes cron script for local AgentMemory-to-OKF submodule sync
resource: agentmemory://observation/obs_mu704foq_d06a503228fb
tags: ["AgentMemory export pagination", "OKF bundle submodule sync", "Hermes cron", "iii invocation timeout", "bash error handling and exit codes", "fileread"]
timestamp: 2026-09-18T13:35:50.376110+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 7
confidence: 1
---
# Summary

The script is a nightly sync utility that pages the AgentMemory export endpoint to avoid iii invocation timeouts, merges chunk exports, transforms them with okf-bridge.py, then commits and pushes to the OKF bundle submodule. It defines explicit failure and success output contracts so cron can report errors rather than fail silently. The observed file content was truncated after the HTTP retry handler, so later implementation details are unavailable.

## Facts
- Bash script /Volumes/AI/agentmemory-hooks/mirror-okf.sh mirrors the local AgentMemory service into the OKF bundle submodule and runs nightly via Hermes cron.
- It targets AgentMemory at http://127.0.0.1:3111, writes the OKF bundle to /Volumes/AI/agentmemory/agentmemory-okf, and transforms output with /Volumes/AI/agentmemory-hooks/okf-bridge.py.
- It reads AGENTMEMORY_SECRET from ~/.agentmemory/.env; if missing it prints AUTH_FAILED and exits 1.
- Export uses POST /agentmemory/export with Bearer auth and JSON maxSessions/offset because GET-with-query returns 404 on this iii build.
- A full export serializes the corpus over the iii state channel and trips the engine invocation timeout with "Invocation stopped" 500 on large stores, so the script pages with CHUNK=500, MAX_EXPORT_TRIES=3, and EXPORT_TIMEOUT=90, retrying with a 5 second sleep.
- Each export chunk is written to a local temp file and the endpoint returns a path; the script reads the file locally because iii cannot stream MB-scale bodies through HTTP responses, then merges pages and takes identical global scopes from the final chunk.
- Hard failures print lines starting with AUTH_FAILED, EXPORT_FAILED, or BRIDGE_FAILED and exit 1 so cron can deliver the message instead of failing silently.
- Success output is exactly COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, or NO_CHANGES, optionally followed by PARENT_POINTER_BUMPED; it commits and pushes into the submodule whose origin is the local bare repo.
- It uses set -o pipefail and mktemp files under /tmp named okf-export-merged-XXXXXX.json and okf-export-page-XXXXXX.json.
- The read output was truncated after the HTTPError retry handler, so later commit and push details are not captured.

## Concepts
- AgentMemory export pagination
- OKF bundle submodule sync
- Hermes cron
- iii invocation timeout
- bash error handling and exit codes

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `/Volumes/AI/agentmemory/agentmemory-okf`

_Importance: 7 · Confidence: 1_
