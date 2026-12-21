---
type: Error
title: himalaya message list fails: unrecognized subcommand
description: Email CLI invocation with message IDs 112072 112071 112049 112053 rejected
resource: agentmemory://observation/obs_mtoxh2q6_a9f1ae12a6a9
tags: ["himalaya email CLI", "CLI subcommand error", "email message listing", "error"]
timestamp: 2026-09-05T22:01:50.092259+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_170041
importance: 3
confidence: 1
---
# Summary

An attempt to list specific email messages by ID via the himalaya CLI failed because the installed version does not support the 'list' subcommand under 'message'. The help output was returned, so the next step is to check 'himalaya message --help' or 'himalaya envelope list' for the correct syntax.

## Facts
- Command run: himalaya message list --account default 112072 112071 112049 112053
- Error: "unrecognized subcommand 'list'" from himalaya message
- Usage hint returned: himalaya message [OPTIONS] <COMMAND>
- Exit code reported as 0 despite error output; timeout was 60s
- Installed himalaya version's message subcommand does not provide a 'list' action (likely renamed/removed in this version)

## Concepts
- himalaya email CLI
- CLI subcommand error
- email message listing

_Importance: 3 · Confidence: 1_
