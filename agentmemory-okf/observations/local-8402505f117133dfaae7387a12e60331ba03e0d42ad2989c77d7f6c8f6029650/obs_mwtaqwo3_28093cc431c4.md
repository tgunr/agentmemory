---
type: FileRead
title: Error handling SSH connection
description: Error invocation remote method
resource: agentmemory://observation/obs_mwtaqwo3_28093cc431c4
tags: ["SSH connection error", "Herpes agent api error", "fileread"]
timestamp: 2026-11-23T13:23:35.515046+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 8
confidence: 0.9
---
# Summary

The agent executed a file read operation on /Users/davec/.hermes/logs, fetching logs from the Hermes agent. During this operation, the agent encountered errors related to an paused SSH connection. This error was triggered by an invocation of a remote method 'hermes:api'. The error affected multiple log files and was visible in the Hermes desktop console logs.

## Facts
- SSH connection "pve" is paused while its managed update is in progress.

## Concepts
- SSH connection error
- Herpes agent api error

_Importance: 8 · Confidence: 0.9_
