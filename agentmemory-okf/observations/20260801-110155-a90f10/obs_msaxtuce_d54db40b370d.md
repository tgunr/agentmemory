---
type: CommandRun
title: Validated profile YAML configs and checked service health
description: Routine check of /Users/davec/.hermes/profiles, port 8081, and launchd job
resource: agentmemory://observation/obs_msaxtuce_d54db40b370d
tags: ["YAML validation", "HTTP health check", "launchd service management", "commandrun"]
timestamp: 2026-08-01T22:23:16.952751+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A terminal command verified that all YAML profile configs are syntactically valid, confirmed the local API server on port 8081 is responding (HTTP 200), and confirmed the llamacpp launchd job is running. Everything is healthy.

## Facts
- All profile config.yaml files under /Users/davec/.hermes/profiles passed YAML validation
- HTTP GET to http://127.0.0.1:8081/v1/models returned status 200
- launchd job com.davec.llamacpp is loaded with PID 54293
- Command was auto-approved despite being flagged for heredoc script execution

## Concepts
- YAML validation
- HTTP health check
- launchd service management

## Files
- `/Users/davec/.hermes/profiles`

_Importance: 3 · Confidence: 1_
