---
type: Error
title: execute_code execution blocked
description: Security policy violation in unattended session
resource: agentmemory://observation/obs_mxos2u42_4fda08ba1216
tags: ["security policy", "unattended session", "arbitrary code execution", "subprocess bypass", "error"]
timestamp: 2026-12-15T14:09:37.010347+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The agent attempted to use the execute_code tool to programmatically modify a shell script in a temporary directory. The execution was blocked by security protocols because the tool allows subprocess calls that could bypass shell-string approval checks during unattended sessions.

## Facts
- The attempt to run arbitrary Python code via execute_code was blocked by the system.
- The error message indicates that single-query runs (-q) started by a Hermes turn are disallowed without explicit user approval.
- The blocked code intended to perform string replacements in /tmp/cc-reset-test.aT5xlW/e2e.sh to modify curl commands for reset-password endpoints.

## Concepts
- security policy
- unattended session
- arbitrary code execution
- subprocess bypass

## Files
- `/tmp/cc-reset-test.aT5xlW/e2e.sh`

_Importance: 5 · Confidence: 1_
