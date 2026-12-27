---
type: discovery
title: ImgTagPlus server on port 5002 not responding
description: Health check and port probe confirm service is down
resource: agentmemory://observation/obs_muwqwxop_b2d497d2c08b
tags: ["health check", "port listening", "server process discovery", "imgtagplus", "discovery"]
timestamp: 2026-10-06T14:00:04.486212+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A health check was run against the ImgTagPlus server expected on localhost port 5002. The /browse endpoint returned HTTP 000 indicating no connection could be established, and lsof confirmed nothing is listening on TCP:5002. A server state/PID file named imgtagplus_server_501.json exists in the macOS temp directory, suggesting the server may have crashed or failed to start cleanly.

## Facts
- curl to http://127.0.0.1:5002/browse returned HTTP 000 (connection failed)
- lsof -iTCP:5002 shows no process listening on port 5002
- Server state file exists at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json
- Command exit code was 0 with no error from the shell itself

## Concepts
- health check
- port listening
- server process discovery
- imgtagplus

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json`

_Importance: 5 · Confidence: 1_
