---
type: CommandRun
title: llama proxy fails to bind on port 9090
description: ssh pve.local diagnostic check
resource: agentmemory://observation/obs_mtk4sxhp_d359ae0fecc2
tags: ["port binding conflict", "address already in use", "llama proxy", "commandrun"]
timestamp: 2026-09-02T13:28:09.610364+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command to pve.local revealed that the llama proxy is not listening on port 9091. The proxy process started and completed application startup, but exited after failing to bind to 127.0.0.1:9090 because the address was already in use. The health endpoint returned no response, indicating the service is down due to a port conflict.

## Facts
- Port 9091 is NOT LISTENING on pve.local
- llama proxy process [2357914] started but failed to bind on 127.0.0.1:9090: address already in use
- Health check curl to http://127.0.0.1:9091/health returned no response
- Proxy log at /tmp/llama_proxy.log shows application startup complete then shutdown due to bind error

## Concepts
- port binding conflict
- address already in use
- llama proxy

## Files
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
