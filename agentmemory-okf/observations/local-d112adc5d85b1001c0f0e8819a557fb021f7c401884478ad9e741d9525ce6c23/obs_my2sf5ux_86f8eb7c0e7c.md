---
type: file_edit
title: Patched kilo-agentmemory-integration skill with new 500-error incident notes
description: Added detailed documentation of concurrent nightly indexer causing heap OOM on paged sessions endpoint
resource: agentmemory://observation/obs_my2sf5ux_86f8eb7c0e7c
tags: ["heap out of memory", "concurrent indexer write storm", "retry with exponential backoff", "agentmemory compose worker", "paged sessions endpoint", "file_edit"]
timestamp: 2026-12-25T09:27:58.569890+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 7
confidence: 1
---
# Summary

The skill "kilo-agentmemory-integration" was patched to document a concurrency bug where the nightly indexer's write storm causes the paged /agentmemory/sessions GET to hit a JavaScript heap OOM (500) in the compose worker. Two fixes were applied: retry logic in am_to_basic_memory.py::_get and a wrapper wait for the indexer to finish before the paged GET step.

## Facts
- Skill "kilo-agentmemory-integration" patched successfully via skill_manage
- New entry documents PAGED /agentmemory/sessions returning 500 when nightly indexer runs concurrently
- Symptom: indexer JSON healthy (indexed: 18, failed: 0) but am_to_basic_memory.py exits 1 with HTTPError 500
- Failing call: GET /agentmemory/sessions with remote error (invocation_stopped), 111270ms
- agentmemory.log shows JavaScript heap out of memory; compose supervisor restarts dist/index.mjs worker
- Heap baseline ~1.7GB RSS on Linux, limit ~4GB, 11k sessions
- Fix (a): am_to_basic_memory.py::_get retries on 5xx/429/URLError/timeout (6 attempts, 15s exponential backoff to 120s max)
- Fix (b): wrapper waits up to 40 min for detached indexer to finish before step 3 to avoid write storm overlap
- Recovery: wait ~10s for worker restart, re-run am_to_basic_memory.py, verify written/skipped and exit=0

## Concepts
- heap out of memory
- concurrent indexer write storm
- retry with exponential backoff
- agentmemory compose worker
- paged sessions endpoint

## Files
- `~/.hermes/scripts/am_to_basic_memory.py`

_Importance: 7 · Confidence: 1_
