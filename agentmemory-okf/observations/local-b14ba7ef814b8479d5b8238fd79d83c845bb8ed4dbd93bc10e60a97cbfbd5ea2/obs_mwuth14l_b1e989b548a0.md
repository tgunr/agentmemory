---
type: CommandRun
title: Test compression endpoint via curl
description: Attempting to reach local compression service
resource: agentmemory://observation/obs_mwuth14l_b1e989b548a0
tags: ["REST API", "HTTP 404", "curl", "compression service", "commandrun"]
timestamp: 2026-11-24T14:55:33.621616+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The user attempted to test the local compression service by sending a sample JSON payload via curl. The request failed because the endpoint returned a 404 Not Found status, indicating the route or service is not properly configured at that address.

## Facts
- Command sent a POST request to http://localhost:3111/compression
- The server responded with an HTTP 404 error
- The request returned in 0.000467s

## Concepts
- REST API
- HTTP 404
- curl
- compression service

_Importance: 4 · Confidence: 1_
