---
type: FileRead
title: AgentMemory OKF mirror script
description: Nightly Bash job exports AgentMemory, transforms it to OKF, and commits/pushes the bundle submodule
resource: agentmemory://observation/obs_mt5jv9j7_e9c2e64cadcc
tags: ["AgentMemory export API", "OKF bundle", "Bash cron automation", "JSON export validation", "git submodule pointer update", "failure contract and exit codes", "fileread"]
timestamp: 2026-08-23T08:33:20.126354+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 7
confidence: 1
---
# Summary

The script automates a nightly AgentMemory-to-OKF mirror by exporting the corpus, transforming it with a Python bridge, and committing or pushing changes in the submodule. It defines explicit success and failure output contracts so cron can report problems instead of failing silently. This is relevant for understanding the pipeline, secret handling, and submodule pointer updates.

## Facts
- The script is a self-contained Bash job that mirrors the local AgentMemory service into the OKF bundle submodule and runs nightly via Hermes cron.
- It reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and calls http://127.0.0.1:3111/agentmemory/export using an Authorization Bearer header, retrying up to 3 times with a 90-second export timeout.
- It rejects failed curl exits, non-200 HTTP responses, and invalid JSON, then transforms the export with /Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py into /Volumes/AI/agentmemory/agentmemory-okf.
- It commits and pushes only when git status is dirty, using git user.email hermes@local and user.name Hermes, and prints COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, or NO_CHANGES.
- It may bump the parent repo submodule pointer and print PARENT_POINTER_BUMPED; hard failures print AUTH_FAILED, EXPORT_FAILED, or BRIDGE_FAILED and exit 1.

## Concepts
- AgentMemory export API
- OKF bundle
- Bash cron automation
- JSON export validation
- git submodule pointer update
- failure contract and exit codes

## Files
- `/Volumes/AI/agentmemory-kilo-hooks/okf_mirror.sh`
- `/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py`
- `/Volumes/AI/agentmemory/agentmemory-okf`

_Importance: 7 · Confidence: 1_
