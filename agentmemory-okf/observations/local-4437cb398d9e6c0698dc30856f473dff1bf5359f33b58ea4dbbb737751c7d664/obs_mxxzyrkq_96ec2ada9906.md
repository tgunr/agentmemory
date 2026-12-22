---
type: CommandRun
title: Himalaya envelope list rejected 'date' argument
description: Terminal command failed with unexpected argument error
resource: agentmemory://observation/obs_mxxzyrkq_96ec2ada9906
tags: ["himalaya CLI", "command line interface", "commandrun"]
timestamp: 2026-12-22T01:00:19.610494+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 4
confidence: 1
---
# Summary

The terminal ran a himalaya CLI command to list email envelopes for date 2026-12-20, but the 'date' argument is not valid for the 'envelope list' subcommand. The command failed with a usage error and must be corrected using the proper CLI options before email retrieval can proceed.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-20 --page-size 40
- Himalaya error: unexpected argument 'date' found
- Exit code: 0, status: ok, is_error: false (pipe succeeded)
- Duration: 207ms
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818

## Concepts
- himalaya CLI
- command line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
