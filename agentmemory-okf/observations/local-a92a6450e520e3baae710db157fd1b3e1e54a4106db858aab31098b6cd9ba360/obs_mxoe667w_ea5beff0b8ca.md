---
type: Error
title: Command Blocked: Dangerous deletion in cron job
description: Terminal tool execution failed due to security policy
resource: agentmemory://observation/obs_mxoe667w_ea5beff0b8ca
tags: ["cron job security", "command sandboxing", "dangerous command prevention", "error"]
timestamp: 2026-12-15T07:40:18.044295+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 6
confidence: 1
---
# Summary

A scheduled cron job attempted to run a terminal command involving file deletions in a sensitive path. The execution was blocked by the security engine because cron jobs lack user presence for interactive approval.

## Facts
- Command attempted: rm -f /tmp/hermes-mailprobe-20261215-0130.mjs /tmp/hermes-mailprobe2-20261215-0130.mjs /tmp/hermes-gmail-err.txt; echo cleaned
- Error: Command flagged as dangerous (delete in root path) during a cron job execution
- Resolution suggestion: Use an alternative approach or set approvals.cron_mode: approve in config.yaml

## Concepts
- cron job security
- command sandboxing
- dangerous command prevention

## Files
- `/tmp/hermes-mailprobe-20261215-0130.mjs`
- `/tmp/hermes-mailprobe2-20261215-0130.mjs`
- `/tmp/hermes-gmail-err.txt`

_Importance: 6 · Confidence: 1_
