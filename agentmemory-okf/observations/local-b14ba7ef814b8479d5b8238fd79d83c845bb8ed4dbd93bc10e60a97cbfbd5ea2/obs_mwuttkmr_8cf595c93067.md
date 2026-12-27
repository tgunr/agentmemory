---
type: CommandRun
title: Compression dry-run reveals 5 failed observations
description: GET /agentmemory/compression endpoint, dryRun=true
resource: agentmemory://observation/obs_mwuttkmr_8cf595c93067
tags: ["memory compression", "compression_failed retryable error", "agentmemory service", "commandrun"]
timestamp: 2026-11-24T15:05:18.771901+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A dry-run query against the local agentmemory compression endpoint returned 5 observations, all with status "failed" and error "compression_failed". None were attempted or recovered in this run, and each is marked retryable with a single attempt recorded, indicating prior compression failures that remain eligible for retry.

## Facts
- Endpoint: http://localhost:3111/agentmemory/compression?sessionId=local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e&limit=5
- dryRun=true; attempted=0; failed=0; recovered=0
- 5 items returned, all status "failed" with error "compression_failed", retryable=true, attempts=1
- Failed observation IDs: obs_mwutn1nt_6411e70875aa, obs_mwutn1qw_a46ab5e60b3c, obs_mwutn1qx_7478ff68395e, obs_mwutn522_79ecd8503087, obs_mwutn58o_6e322e17fdc7
- nextCursor provided for pagination through more results
- HTTP 200, request duration ~19.77s

## Concepts
- memory compression
- compression_failed retryable error
- agentmemory service

_Importance: 5 · Confidence: 1_
