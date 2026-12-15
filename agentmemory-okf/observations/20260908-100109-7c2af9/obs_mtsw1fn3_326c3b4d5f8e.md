---
type: Error
title: Code execution failed: search_files command not found
description: Attempt to verify AgentMemory and OKF skills via subprocess
resource: agentmemory://observation/obs_mtsw1fn3_326c3b4d5f8e
tags: ["subprocess execution error", "environment path configuration", "skill verification", "error"]
timestamp: 2026-09-08T16:32:45.409011+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

An attempt was made to programmatically check for the presence of 'agentmemory-hermes-integration' and 'OKF' using a shell command via Python's subprocess module. The execution failed because 'search_files' is not a valid system command or executable available in the current environment.

## Facts
- The script attempted to call 'search_files' as a subprocess.
- The execution failed with FileNotFoundError: [Errno 2] No such file or directory: 'search_files'.
- The environment does not have 'search_files' in its PATH or as a standalone executable.

## Concepts
- subprocess execution error
- environment path configuration
- skill verification

_Importance: 4 · Confidence: 1_
