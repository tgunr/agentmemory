---
type: Error
title: execute_code execution blocked by security policy
description: Attempted to run arbitrary Python code containing shell subprocesses during a cron job
resource: agentmemory://observation/obs_mxo8lw9f_e60eaeb0bc49
tags: ["security policy", "unattended session", "subprocess bypass", "cron mode", "cron mode", "error"]
timestamp: 2026-12-15T05:04:33.939992+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 7
confidence: 1
---
# Summary

The system blocked an attempt to execute Python code that used a terminal wrapper to run shell commands. This is a security measure for unattended/cron sessions to prevent unapproved subprocess execution.

## Facts
- The tool call to execute_code was blocked due to security restrictions on unattended sessions.
- The code attempted to use hermes_tools.terminal to run shell commands (ps aux, grep).
- Security policy prevents arbitrary local Python with subprocess calls in cron mode to avoid bypassing shell-string approval checks.

## Concepts
- security policy
- unattended session
- subprocess bypass
- cron mode
- cron mode

_Importance: 7 · Confidence: 1_
