---
type: Error
title: hermes CLI command failed with exit code 255
description: Config, session reset, and status help commands all failed
resource: agentmemory://observation/obs_mta6mx3v_ab4fb0e5b642
tags: ["CLI unavailable", "hermes tooling", "error"]
timestamp: 2026-08-26T14:21:46.649463+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The hermes CLI appears to be unavailable or non-functional in the current environment. All three attempted subcommands (config set, session reset, status) failed with exit code 255 and produced no output, suggesting the hermes binary is either not installed, not on PATH, or crashing on startup.

## Facts
- Command `hermes config set --help`, `hermes session reset --help`, and `hermes status` all returned exit code 255
- Output was empty (no stdout captured)
- Exit code 255 typically indicates command not found or fatal error

## Concepts
- CLI unavailable
- hermes tooling

_Importance: 4 · Confidence: 1_
