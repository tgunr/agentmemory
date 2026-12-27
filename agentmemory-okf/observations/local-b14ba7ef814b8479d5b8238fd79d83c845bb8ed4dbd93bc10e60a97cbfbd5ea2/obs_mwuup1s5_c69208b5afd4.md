---
type: CommandRun
title: Circuit breaker status check shows open state
description: Local agent memory service health check via localhost:3111
resource: agentmemory://observation/obs_mwuup1s5_c69208b5afd4
tags: ["circuit breaker", "agent memory service health check", "half-open state transition", "commandrun"]
timestamp: 2026-11-24T15:29:47.333430+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command checked the agent memory service's circuit breaker endpoint to assess service health. The breaker is currently open after 1 failure, opened 5750ms ago, and must wait 30000ms total before attempting half-open recovery. The diagnostic completed successfully.

## Facts
- Command queried http://localhost:3111/agentmemory/status using AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Circuit breaker state: open, failures: 1, openedAt: 1795534181529
- 5750ms elapsed since opened; requires 30000ms before half-open transition
- Command exited with code 0 after 11093ms duration

## Concepts
- circuit breaker
- agent memory service health check
- half-open state transition

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
