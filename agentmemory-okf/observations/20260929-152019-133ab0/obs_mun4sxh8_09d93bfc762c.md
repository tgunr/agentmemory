---
type: FileRead
title: Inspect environment factory functions
description: Reading local.py to understand subprocess environment construction
resource: agentmemory://observation/obs_mun4sxh8_09d93bfc762c
tags: ["subprocess environment management", "secret scrubbing", "profile isolation", "environment inheritance", "fileread"]
timestamp: 2026-09-29T20:31:10.457484+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

The user inspected the implementation of environment builders in `local.py`. This reveals how the agent manages environment isolation, secret scrubbing, and profile-specific home directories when spawning child processes.

## Facts
- The file contains `build_subprocess_env` and `served_profile_child_env` functions.
- `build_subprocess_env` handles secret scrubbing, profile home inheritance, and extra environment variables.
- `served_profile_child_env` manages environments for processes acting on behalf of a specific profile, handling target homes and credential inheritance.
- The logic includes mechanisms to strip launch profile residue (`strip_launch_profile_env`) and scrub credentials to prevent profile leakage.

## Concepts
- subprocess environment management
- secret scrubbing
- profile isolation
- environment inheritance

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`

_Importance: 6 · Confidence: 1_
