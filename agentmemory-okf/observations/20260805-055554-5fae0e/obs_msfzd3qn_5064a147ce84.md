---
type: FileRead
title: Read Hermes Web UI startup logs
description: Checking for startup errors in webui.log
resource: agentmemory://observation/obs_msfzd3qn_5064a147ce84
tags: ["port conflict", "server bootstrap", "address already in use", "fileread"]
timestamp: 2026-08-05T11:05:06.092615+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

The log file reveals a fatal error preventing the Hermes Web UI from starting. An existing process is already occupying port 8787, causing a loop of failed bootstrap attempts.

## Facts
- The Hermes Web UI fails to start due to a port conflict.
- Error message: "FATAL: Another server is already responding on 127.0.0.1:8787."
- Config file located at /Users/davec/.hermes/config.yaml
- The application is attempting to bind to 0.0.0.0:8787

## Concepts
- port conflict
- server bootstrap
- address already in use

## Files
- `/Users/davec/.hermes/logs/webui.log`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
