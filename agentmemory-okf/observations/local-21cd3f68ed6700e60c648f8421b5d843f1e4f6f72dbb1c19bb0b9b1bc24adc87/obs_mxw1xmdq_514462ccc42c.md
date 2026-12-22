---
type: FileRead
title: HTTP fetcher module with retries and politeness
description: Python source using urllib with bounded retries, timeouts, and per-host delay
resource: agentmemory://observation/obs_mxw1xmdq_514462ccc42c
tags: ["HTTP fetcher", "retry logic", "per-host rate limiting", "Python urllib", "charset decoding", "fileread"]
timestamp: 2026-12-20T16:19:53.102220+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The observation shows Python source code for an HTTP fetching module designed around a pluggable fetcher abstraction (fetch(url) -> FetchResult) to keep the network path testable. It implements timeouts, bounded retries on rate-limit and server-error statuses, gzip-aware body handling, and per-host politeness delays, with FetchError surfacing one-line failures per source.

## Facts
- MAX_BODY_BYTES = 8 * 1024 * 1024 (8MB hard cap on response body)
- RETRY_STATUSES = frozenset({408, 425, 429, 500, 502, 503, 504})
- DEFAULT_ACCEPT covers RSS, Atom, XML, HTML, and */* with quality values
- FetchError carries url, reason, and optional HTTP status; raised on network or retry-exhausted failures
- FetchResult dataclass holds url, final_url, status, headers, body, content_type, charset, fetched_at, elapsed
- decode_body tries declared charset, then utf-8, windows-1252, latin-1, finally utf-8 with errors=replace
- Fetcher wraps urllib.request with user_agent, timeout, max_retries, backoff, and per-host delay parameters

## Concepts
- HTTP fetcher
- retry logic
- per-host rate limiting
- Python urllib
- charset decoding

## Files
- `unknown`

_Importance: 5 · Confidence: 1_
