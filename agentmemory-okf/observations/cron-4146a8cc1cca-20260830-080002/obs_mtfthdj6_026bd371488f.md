---
type: Error
title: execute_code blocked by security policy
description: Attempted to run shell commands via Python subprocesses
resource: agentmemory://observation/obs_mtfthdj6_026bd371488f
tags: ["security policy enforcement", "subprocess bypass", "command injection prevention", "error"]
timestamp: 2026-08-30T13:00:10.048979+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_080002
importance: 5
confidence: 1
---
# Summary

An attempt to use execute_code to probe the environment (email triage markers, himalaya account list, and date) was blocked. The security layer prevents using execute_code to bypass shell-string approval checks through subprocess calls.

## Facts
- User attempted to execute a Python script via execute_code to run shell commands (cat, which, date)
- The execution was blocked by a security policy preventing arbitrary local Python subprocess calls
- The error message highlights a risk regarding cron jobs running without user approval

## Concepts
- security policy enforcement
- subprocess bypass
- command injection prevention

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
