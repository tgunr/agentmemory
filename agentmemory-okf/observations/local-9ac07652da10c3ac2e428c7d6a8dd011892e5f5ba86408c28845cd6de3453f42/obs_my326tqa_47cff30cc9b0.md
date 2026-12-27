---
type: CommandRun
title: execute_code blocked: unattended cron Python execution denied
description: post_tool_call hook output for cron task 4146a8cc1cca
resource: agentmemory://observation/obs_my326tqa_47cff30cc9b0
tags: ["cron job security", "unattended code execution", "sandboxing", "Hermes cron", "approvals.cron_mode", "commandrun"]
timestamp: 2026-12-25T14:01:25.762508+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 5
confidence: 1
---
# Summary

A Python script intended to inspect Hermes cron jobs for inbox-related entries was rejected by the execution sandbox because cron jobs run unattended and arbitrary Python could bypass shell-string approval checks. No code executed; the agent must use standard file-reading tools or explicitly approve the cron profile to proceed.

## Facts
- Tool execute_code was called with Python to read /Users/davec/.hermes/cron/jobs.json and print jobs whose prompt or name contains "inbox"
- Execution was BLOCKED with error: arbitrary local Python (including subprocess) is disallowed in unattended cron sessions without user approval
- Error message advises using normal tools instead, or setting approvals.cron_mode: approve only if the cron profile is intentionally trusted
- tool_calls_made: 0, duration_seconds: 0 — code did not run
- Task ID: cron:4146a8cc1cca:5345ffcfa70c4931b724cef188dcbc1b, turn ID ends in 35c03679

## Concepts
- cron job security
- unattended code execution
- sandboxing
- Hermes cron
- approvals.cron_mode

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
