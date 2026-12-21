---
type: Error
title: himalaya lacks 'thread' subcommand
description: Attempt to read email thread 112112 failed with CLI usage error
resource: agentmemory://observation/obs_mtsfx7oy_4743185bf20b
tags: ["himalaya CLI", "email thread reading", "shell error handling", "pipe masking exit code", "error"]
timestamp: 2026-09-08T09:01:34.636021+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_040039
importance: 3
confidence: 1
---
# Summary

Attempting to read email thread 112112 with the himalaya CLI failed because the installed version does not support a 'thread' subcommand. The pipe to head masked the non-zero exit status as 0, so error detection must inspect stderr rather than exit code. Need to check himalaya --help for the supported subcommands or use an alternative mailbox tool.

## Facts
- Command: himalaya thread read 112112 --account default 2>&1 | head -400
- Output: "error: unrecognized subcommand 'thread'"
- himalaya CLI printed usage: himalaya [OPTIONS] [COMMAND] and suggested '--help'
- Exit code 0 due to the pipe through head, masking the real failure
- No thread output was retrieved

## Concepts
- himalaya CLI
- email thread reading
- shell error handling
- pipe masking exit code

_Importance: 3 · Confidence: 1_
