---
type: Error
title: execute_code blocked in cron session
description: Arbitrary Python execution denied during unattended cron run
resource: agentmemory://observation/obs_my1yi3zb_2884d6a0c59c
tags: ["execute_code security restriction", "cron unattended execution policy", "approvals.cron_mode", "error"]
timestamp: 2026-12-24T19:30:27.623770+00:00
source: agentmemory
session_id: local-1088f65352c9a7ed863383281a663aaa80a36bd640233ae92683d9089e20f1a7
importance: 5
confidence: 1
---
# Summary

A cron job attempted to use execute_code to read and parse a terminal output log file, but the call was blocked by a security policy that prevents arbitrary Python execution in unattended sessions. The policy exists because execute_code can invoke subprocess calls that bypass shell-string approval checks. The job must either use normal tools or have approvals.cron_mode configured for trusted profiles.

## Facts
- Tool execute_code attempted to run Python reading /Users/davec/.hermes/cache/terminal-output/out-1798140616-29161-6c40.log
- Blocked because execute_code can run arbitrary local Python including subprocess calls bypassing shell-string approval checks
- Cron jobs run without a user present to approve, so execution is denied in unattended sessions
- Suggested alternatives: use normal tools, or set approvals.cron_mode if the cron profile is intentionally trusted
- Task ID: cron:4146a8cc1cca:30431d759d2640d6bc2ad422d8294150

## Concepts
- execute_code security restriction
- cron unattended execution policy
- approvals.cron_mode

## Files
- `/Users/davec/.hermes/cache/terminal-output/out-1798140616-29161-6c40.log`

_Importance: 5 · Confidence: 1_
