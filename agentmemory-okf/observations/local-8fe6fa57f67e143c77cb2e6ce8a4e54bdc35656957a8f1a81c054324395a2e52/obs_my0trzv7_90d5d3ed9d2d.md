---
type: Error
title: execute_code blocked in cron session
description: Unattended cron job attempted arbitrary Python; security policy rejected it
resource: agentmemory://observation/obs_my0trzv7_90d5d3ed9d2d
tags: ["cron security policy", "execute_code approval", "unattended execution", "error"]
timestamp: 2026-12-24T00:30:24.595556+00:00
source: agentmemory
session_id: local-8fe6fa57f67e143c77cb2e6ce8a4e54bdc35656957a8f1a81c054324395a2e52
importance: 5
confidence: 1
---
# Summary

An unattended cron session tried to run arbitrary Python via execute_code to inspect cached email envelope JSON files. The security policy blocked it because cron lacks interactive approval for subprocess-capable execution. The intended email triage logic did not run and must be performed with normal tools or a trusted cron profile.

## Facts
- Tool execute_code was invoked during cron task cron:4146a8cc1cca:fab77f08c92446cf87c4c90e0d6f8991
- Execution was blocked because execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so the call is disallowed unless approvals.cron_mode is set to approve
- The blocked code attempted to read /tmp/hz-default.json and /tmp/hz-gmail.json and print email envelopes, collapsing "Re: Hermes Agent" and "Cron <root@pve>" noise
- No code ran; duration 0 seconds, 0 tool calls made

## Concepts
- cron security policy
- execute_code approval
- unattended execution

## Files
- `/tmp/hz-default.json`
- `/tmp/hz-gmail.json`

_Importance: 5 · Confidence: 1_
