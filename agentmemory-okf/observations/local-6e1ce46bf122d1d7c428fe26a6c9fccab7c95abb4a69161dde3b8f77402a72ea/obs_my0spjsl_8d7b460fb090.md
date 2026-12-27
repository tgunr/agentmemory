---
type: Error
title: execute_code blocked in cron/unattended mode
description: Attempted to parse /tmp/icloud_today.txt sender counts
resource: agentmemory://observation/obs_my0spjsl_8d7b460fb090
tags: ["cron approval policy", "execute_code security restriction", "unattended session", "error"]
timestamp: 2026-12-24T00:00:30.837749+00:00
source: agentmemory
session_id: local-6e1ce46bf122d1d7c428fe26a6c9fccab7c95abb4a69161dde3b8f77402a72ea
importance: 4
confidence: 1
---
# Summary

An unattended cron job attempted to run arbitrary Python via execute_code to parse /tmp/icloud_today.txt and tally senders. The security policy blocked it because cron sessions lack user approval for arbitrary code execution. The parsing logic was never executed; normal approved tools should be used instead, or cron_mode approvals must be explicitly enabled for this profile.

## Facts
- Tool execute_code was invoked from a cron task (task_id cron:4146a8cc1cca:...)
- Execution was blocked by security policy: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so unattended execution is disallowed unless approvals.cron_mode is set to approve
- The intended code parsed /tmp/icloud_today.txt, filtering lines containing '┆' (excluding those starting with '├' or '╞'), splitting on '┆', requiring at least 6 parts with a leading digit, then counting senders via collections.Counter on column index 3
- No code ran; tool_output status was error with zero tool_calls_made

## Concepts
- cron approval policy
- execute_code security restriction
- unattended session

## Files
- `/tmp/icloud_today.txt`

_Importance: 4 · Confidence: 1_
