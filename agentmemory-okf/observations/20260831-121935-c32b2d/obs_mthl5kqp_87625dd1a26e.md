---
type: discovery
title: Hermes OKF and agent-memory scripts found
description: Listed ~/.hermes/scripts and inspected OKF conversion and ingestion script functions
resource: agentmemory://observation/obs_mthl5kqp_87625dd1a26e
tags: ["OKF document format", "agent memory ingestion", "Python urllib HTTP client", "frontmatter parsing", "local HTTP service", "discovery"]
timestamp: 2026-08-31T18:42:34.941581+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

The terminal inspection located existing Hermes OKF-related tooling and showed that one script converts OKF documents into memory posts against a local service. This establishes available integration points for indexing or syncing OKF content with agent memory.

## Facts
- Scripts present include grok_to_okf.py, okf_to_agentmemory.py, nightly_okf_index.sh, hermes-okf-mirror.sh, am.py, and related helper scripts.
- okf_to_agentmemory.py uses urllib.request and urllib.error, with DEFAULT_URL set to http://localhost:3111.
- Its functions include load_secret, parse_frontmatter, extract_project, detect_source, build_memory, and post_remember(url, secret, payload, retries=3).
- post_remember sends an HTTP request and handles HTTPError and URLError with a 30-second timeout and retry parameter.
- grok_to_okf.py defines helpers including find_backend_json, parse_resp_time, iso, yaml_quote, linear_thread, walk, render, and main.

## Concepts
- OKF document format
- agent memory ingestion
- Python urllib HTTP client
- frontmatter parsing
- local HTTP service

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/Users/davec/.hermes/scripts/grok_to_okf.py`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 6 · Confidence: 1_
