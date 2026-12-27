---
type: CommandRun
title: Bulk OKF-to-agent-memory indexing test on 1470 unindexed docs
description: Post_tool_call test in /home/davec verifying OKF bundle ingestion into memory server on localhost:3111
resource: agentmemory://observation/obs_mxu7xd3q_1940353ccc94
tags: ["OKF (Open Knowledge Format) bundle ingestion", "agent memory server REST API (POST /remember style)", "frontmatter parsing and memory payload construction", "bulk indexing / idempotency via indexed.json state file", "Python heredoc script execution", "commandrun"]
timestamp: 2026-12-19T09:32:06.422510+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

The agent ran a dry-run test of the OKF-to-agentmemory pipeline, confirming that unindexed markdown docs in the OKF bundle are parsed, built into memory payloads, and successfully accepted by the local agent memory server with 201 responses. This validates the bulk indexing path before processing the remaining ~1467 documents. The per-doc latency (~5s) suggests full ingestion of 1470 docs would take hours if sequential and may need batching or parallelism.

## Facts
- Ran a heredoc python3 script that executed /home/davec/.hermes/scripts/okf_to_agentmemory.py with __name__='not_main' to load functions load_secret, parse_frontmatter, build_memory, post_remember.
- State loaded from /home/davec/data/okf/indexed.json; bundle at /home/davec/data/okf/bundle; found 1470 unindexed .md files (index.md excluded), first three named hermes__01ee7c61f99f.md, hermes__0f34d0593386.md, hermes__0f99e600123d.md.
- Each test doc produced payload content ~4123 chars with concepts ['okf','okf-hermes','hermes','hermes://session/<uuid>'].
- POST to http://127.0.0.1:3111 using secret from load_secret(None) returned HTTP 201 for all three docs, taking ~5.0-5.9s per doc (first request latency includes startup).
- Command exited 0 in ~17.9s; tool reported the command was flagged for script execution via heredoc and auto-approved by an earlier 'always' approval saved by the user.

## Concepts
- OKF (Open Knowledge Format) bundle ingestion
- agent memory server REST API (POST /remember style)
- frontmatter parsing and memory payload construction
- bulk indexing / idempotency via indexed.json state file
- Python heredoc script execution

## Files
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/bundle`

_Importance: 6 · Confidence: 1_
