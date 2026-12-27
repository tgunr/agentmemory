---
type: CommandRun
title: vitest run reveals viewer-host test failures due to invalid port -2
description: Ran npx vitest run --exclude test/integration.test.ts in /Volumes/AI/agentmemory
resource: agentmemory://observation/obs_mrtnunpc_7839ce46bd0d
tags: ["vitest", "TypeError ERR_INVALID_URL", "proxyToRestApi", "BM25 index persistence", "viewer server host binding", "commandrun"]
timestamp: 2026-07-20T20:11:53.848847+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 6
confidence: 1
---
# Summary

Executed the project test suite via vitest; two viewer host-binding tests fail because the server attempts to fetch http://127.0.0.1:-2/..., where port -2 is invalid, causing ERR_INVALID_URL in proxyToRestApi. The output also includes repeated BM25/vector index persistence warnings about timeouts and shard inconsistencies, suggesting broader infra instability during the test run.

## Facts
- Command: cd /Volumes/AI/agentmemory; export PATH; unset PYTHONPATH; npx vitest run --exclude test/integration.test.ts
- Two tests fail in test/viewer-host.test.ts under "startViewerServer host binding": "returns 401 for non-Bearer API calls when bind is non-loopback" and "does not require inbound auth on the loopback default bind"
- Root error: TypeError: Failed to parse URL from http://127.0.0.1:-2/agentmemory/livez (code ERR_INVALID_URL, invalid port -2)
- Error stack traces to proxyToRestApi at src/viewer/server.ts:445:22, called from Server handler at src/viewer/server.ts:322:13
- Additional BM25/vector index persistence warnings: shard write failed, manifest write timed out after commit, BM25 shard missing, BM25 shard length mismatch (expected 80 actual 81), audit write timed out after 30000ms
- agentmemory context generation logs appear interleaved in stderr/stdout

## Concepts
- vitest
- TypeError ERR_INVALID_URL
- proxyToRestApi
- BM25 index persistence
- viewer server host binding

## Files
- `/Volumes/AI/agentmemory/test/viewer-host.test.ts`
- `/Volumes/AI/agentmemory/src/viewer/server.ts`
- `/tmp/vitest-full.log`

_Importance: 6 · Confidence: 1_
