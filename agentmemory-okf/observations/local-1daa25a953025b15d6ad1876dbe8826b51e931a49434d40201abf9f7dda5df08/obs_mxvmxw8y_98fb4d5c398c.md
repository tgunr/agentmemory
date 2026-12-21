---
type: Search
title: Inspected OKF to AgentMemory indexing script
description: Grep found local state, idempotency, stats, and error handling logic
resource: agentmemory://observation/obs_mxvmxw8y_98fb4d5c398c
tags: ["AgentMemory ingestion", "OKF bundle indexing", "idempotent document indexing", "local JSON state with content hashes", "CLI chunking and dry-run", "HTTP failure handling", "search"]
timestamp: 2026-12-20T09:20:11.650034+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 4
confidence: 1
---
# Summary

A terminal grep inspected the OKF-to-AgentMemory conversion script for indexing and failure behavior. The script posts bundles to AgentMemory, tracks indexed documents in local JSON state, and skips unchanged or already indexed docs to preserve idempotency. This clarifies progress, deduplication, and operational error handling for cron indexing.

## Facts
- Command grepped /home/davec/.hermes/scripts/okf_to_agentmemory.py for print, json.dump, indexed, skipped, and failed patterns with a 30-second timeout; exit code was 0.
- DEFAULT_STATE is os.path.expanduser("~/data/okf/indexed.json"); the state maps filename to content hash.
- Comments state AgentMemory has no native upsert key, so indexed ids are recorded locally and already-indexed docs with unchanged mtime/content are skipped.
- Stats are initialized as indexed, skipped, failed, and total = len(docs); the final summary is printed with json.dumps(stats, indent=2).
- Idempotency logic skips a doc when the same content is already indexed; CLI options include chunking and pause every N indexed docs, with progress saved per doc.
- Payload is serialized with json.dumps(payload).encode("utf-8"); dry-run prints "[dry-run] would index {fname} ({payload['concepts']})".
- Errors include missing AGENTMEMORY_SECRET (via --secret or ~/.agentmemory/.env) and missing bundle directory; failures print HTTP status and first 120 chars of response to stderr, and exceptions print ERROR for the filename.

## Concepts
- AgentMemory ingestion
- OKF bundle indexing
- idempotent document indexing
- local JSON state with content hashes
- CLI chunking and dry-run
- HTTP failure handling

## Files
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/okf/indexed.json`

_Importance: 4 · Confidence: 1_
