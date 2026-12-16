---
type: Error
title: Terminal command blocked by safety filter
description: Attempted recursive delete in automated execution
resource: agentmemory://observation/obs_mxorfc14_4ab89a6beec3
tags: ["command safety filtering", "recursive delete protection", "automated environment setup", "error"]
timestamp: 2026-12-15T13:51:20.488759+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The agent attempted to run a complex shell script to initialize a test workspace by cleaning a directory and copying files from various locations. The security layer blocked the command due to the 'rm -rf' operation being executed in an automated context without explicit permission.

## Facts
- Command included 'rm -rf' on a variable-based path $TT
- The execution was flagged as a dangerous recursive delete
- System blocked the command because it was run in single-query mode without user approval
- The command intended to setup a test environment in ~/.hermes/cache/scratch/cc-reset-test

## Concepts
- command safety filtering
- recursive delete protection
- automated environment setup

## Files
- `~/.hermes/cache/scratch/cc-reset-test`
- `/Users/davec/.hermes/kanban/workspaces/t_12c0beb7`

_Importance: 5 · Confidence: 1_
