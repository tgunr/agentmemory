---
type: CommandRun
title: himalaya envelope list failed: unexpected --folder argument
description: Cron task email-check command used unsupported flag
resource: agentmemory://observation/obs_my0qjzmc_f84a01d64245
tags: ["himalaya CLI", "email envelope listing", "CLI argument compatibility", "commandrun"]
timestamp: 2026-12-23T23:00:12.180324+00:00
source: agentmemory
session_id: local-f9017372f373708e5767e03d8ff062c6f9f9c245f3fa25a2de2633c1188b58ab
importance: 3
confidence: 1
---
# Summary

A cron-scheduled email check invoked himalaya envelope list with --folder INBOX and --page-size 25 flags, but the installed himalaya version does not accept --folder. Only --account is supported per the usage hint. The command needs adjustment to a supported form.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25
- Error: unexpected argument '--folder' found
- Usage: himalaya envelope list --account <NAME>
- Exit code 0 but error output present

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument compatibility

_Importance: 3 · Confidence: 1_
