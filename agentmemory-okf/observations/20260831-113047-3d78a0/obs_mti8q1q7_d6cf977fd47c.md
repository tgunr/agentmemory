---
type: CommandRun
title: Check agentmemory service health and auth status
description: Verified agentmemory launchd job, port 3111 health endpoint, and env file presence
resource: agentmemory://observation/obs_mti8q1q7_d6cf977fd47c
tags: ["agentmemory", "launchd / launchctl", "HTTP 401 unauthorized", "health endpoint", ".env secrets", "commandrun"]
timestamp: 2026-09-01T05:42:21.243609+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A terminal check confirmed the agentmemory service is running under launchd, but its health endpoint responds with HTTP 401, indicating authentication is required. A .env file containing secrets is present alongside the service.

## Facts
- agentmemory runs as a launchd job with PID 17629 and label com.github.agentmemory
- Health endpoint http://localhost:3111/agentmemory/health returns HTTP 401 (unauthorized)
- A secret file exists at ~/.agentmemory/.env

## Concepts
- agentmemory
- launchd / launchctl
- HTTP 401 unauthorized
- health endpoint
- .env secrets

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
