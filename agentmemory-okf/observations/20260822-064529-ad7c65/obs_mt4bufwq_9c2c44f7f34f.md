---
type: Error
title: Test script failed: HermesCLI.__init__() unexpected keyword 'dst'
description: Simulating slash worker import of cli module from source tree
resource: agentmemory://observation/obs_mt4bufwq_9c2c44f7f34f
tags: ["HermesCLI constructor signature", "slash worker simulation", "error"]
timestamp: 2026-08-22T12:00:58.630654+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

A diagnostic script attempted to instantiate HermesCLI with dst=None, interactive=False, model_override=None, profile_home=... to reproduce slash worker behavior and capture subprocess.run calls for /optimize. It failed immediately because the constructor signature doesn't include a 'dst' parameter, so no command processing or subprocess capture occurred.

## Facts
- cli module loaded from /Users/davec/.hermes/hermes-agent/cli.py
- HermesCLI has process_command method: True
- HermesCLI.__init__() does not accept 'dst' keyword argument
- Script aborted at line 15 before testing /optimize command processing

## Concepts
- HermesCLI constructor signature
- slash worker simulation

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
