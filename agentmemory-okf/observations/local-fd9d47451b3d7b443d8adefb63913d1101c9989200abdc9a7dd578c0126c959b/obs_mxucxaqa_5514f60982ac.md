---
type: CommandRun
title: AgentMemory service health check on port 3111
description: Post-wait verification after 45s sleep
resource: agentmemory://observation/obs_mxucxaqa_5514f60982ac
tags: ["health check", "agentmemory service", "function metrics", "monitoring", "commandrun"]
timestamp: 2026-12-19T11:52:01.426165+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

After a 45-second wait, the agentmemory service on port 3111 was confirmed listening and healthy. Both livez and authenticated health endpoints returned success, though function metrics show a high failure-to-success ratio for mem::compress and mem::summarize, which may warrant investigation.

## Facts
- Service listening on 0.0.0.0:3111 (ss confirmed LISTEN)
- /agentmemory/livez returned HTTP 200
- /agentmemory/health reported status "healthy"
- mem::compress metrics: 44357 successes, 68339 failures
- mem::summarize metrics: 10046 successes, 45142 failures
- Secret read from /home/davec/.agentmemory/.env via AGENTMEMORY_SECRET
- Command duration 48737ms, exit code 0

## Concepts
- health check
- agentmemory service
- function metrics
- monitoring

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
