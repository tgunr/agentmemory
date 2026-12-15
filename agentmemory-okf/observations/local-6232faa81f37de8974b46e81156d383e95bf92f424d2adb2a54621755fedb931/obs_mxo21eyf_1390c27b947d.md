---
type: Error
title: execute_code blocked by security policy
description: Attempted to run Python script with terminal commands via cron
resource: agentmemory://observation/obs_mxo21eyf_1390c27b947d
tags: ["security policy", "cron job security", "arbitrary code execution", "unattended session", "himalaya", "error"]
timestamp: 2026-12-15T02:00:40.695724+00:00
source: agentmemory
session_id: local-6232faa81f37de8974b46e81156d383e95bf92f424d2adb2a54621755fedb931
importance: 7
confidence: 1
---
# Summary

A task attempted to execute a Python script containing shell commands via execute_code. The action was blocked by the security engine because cron jobs running arbitrary code bypass shell-string approval checks in unattended sessions.

## Facts
- Tool: execute_code
- Error: BLOCKED due to arbitrary local Python and subprocess execution in an unattended/cron session
- The script attempted to check himalaya availability, account lists, and config.toml contents
- Policy requires manual approval or specific approvals.cron_mode configuration for cron jobs

## Concepts
- security policy
- cron job security
- arbitrary code execution
- unattended session
- himalaya

## Files
- `~/.config/himalaya/config.toml`

_Importance: 7 · Confidence: 1_
