---
type: CommandRun
title: Himalaya envelope list fails with invalid -f argument
description: Terminal command returned exit code 2 after 211ms
resource: agentmemory://observation/obs_mxzvhanu_a0072a320563
tags: ["CLI command error", "himalaya email client", "invalid argument", "commandrun"]
timestamp: 2026-12-23T08:30:18.426703+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

A himalaya CLI command to list envelopes from INBOX failed because the -f flag is not recognized by the envelope list subcommand. The command exited with code 2 after 211ms, indicating a CLI argument parsing error rather than an account or network failure.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -f INBOX -s 25 2&>1
- Exit code: 2
- Error: unexpected argument '-f' found
- Duration: 211ms
- Task ID: cron:4146a8cc1cca:6f68a8f2bc234c149e0a4f5e5853cdd6

## Concepts
- CLI command error
- himalaya email client
- invalid argument

_Importance: 3 · Confidence: 1_
