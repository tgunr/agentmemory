---
type: FileRead
title: OPERATIONS.md lines 58-117: sandbox, logging, job model, rate limits
description: imgtagplus-fork docs/OPERATIONS.md (125 lines total)
resource: agentmemory://observation/obs_mupv9adn_56b38ecb8d69
tags: ["sandbox controls", "rate limiting", "job model", "logging", "fileread"]
timestamp: 2026-10-01T18:27:16.036909+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the middle-to-late section of OPERATIONS.md covering server lifecycle, sandbox controls, logging, job model, rate limiting, and environment files. The document confirms single-job concurrency, per-IP rate limits, and sandbox defaults relevant to running the local web server.

## Facts
- PID file stored in system temp dir, namespaced by user ID; startup success gated on http://127.0.0.1:5000/health returning HTTP 200; stop validates PID looks like an ImgTagPlus server
- Sandbox: IMGTAGPLUS_FFSA=1 enables full filesystem access; IMGTAGPLUS_SANDBOX_DIR sets sandbox root; default sandboxed rooted at ./sandbox; headless CLI runs are local and bypass the server sandbox layer
- Logging: per-run file imgtagplus_YYYYMMDD_HHMMSS.log in cwd; file logging always DEBUG; console INFO (WARNING in silent mode); browser live log panel mirrors runtime records; /api/logs/download returns newest matching log
- Job model: only one tagging job at a time; no queue, multi-user scheduling, or persistent run history beyond logs and XMP files; parallelism requires separate processes avoiding overlapping writes
- Rate limiting: per-client-IP 10s sliding window — /api/browse 100 req/10s, /api/tag 10 req/10s, /api/stream 5 concurrent SSE; exceeding returns HTTP 429; in-memory, resets on restart
- Environment variables can be set in .env files; .gitignore excludes .env* patterns

## Concepts
- sandbox controls
- rate limiting
- job model
- logging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/OPERATIONS.md`

_Importance: 4 · Confidence: 1_
