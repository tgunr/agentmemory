---
type: Error
title: Terminal command blocked by safety filter
description: Attempted remote msmtp setup via scp and ssh
resource: agentmemory://observation/obs_mxowy7c9_ab78c84bf907
tags: ["security policy", "remote shell execution", "msmtp configuration", "command injection prevention", "error"]
timestamp: 2026-12-15T16:25:58.953948+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The agent attempted to deploy an msmtp setup script to a remote host 'pro.local'. The terminal tool blocked the execution because the command sequence included a file deletion that triggered security protocols for non-interactive turns.

## Facts
- Command attempted to execute a complex script involving scp, grep on ~/.hermes/.env, and ssh to pro.local
- The command was blocked because it contained a 'delete in root path' pattern (rm -f /tmp/...) during a single-query run without explicit user approval
- The safety mechanism prevents dangerous commands in automated modes unless configured otherwise in config.yaml

## Concepts
- security policy
- remote shell execution
- msmtp configuration
- command injection prevention

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
