---
type: CommandRun
title: himalaya message get failed: unrecognized subcommand
description: Terminal command attempted to fetch email message 112049 via himalaya CLI
resource: agentmemory://observation/obs_mtozluzh_7ba75b1f7132
tags: ["CLI subcommand error handling", "himalaya email client", "commandrun"]
timestamp: 2026-09-05T23:01:32.562408+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 3
confidence: 1
---
# Summary

Attempted to retrieve email message 112049 from the default account using the himalaya CLI, but the 'get' subcommand is not recognized by the himalaya message command. The CLI suggested 'edit' as a similar existing subcommand instead.

## Facts
- Command: himalaya message get --account default 112049
- Error: unrecognized subcommand 'get'
- CLI tip: similar subcommand exists: 'edit'
- Usage: himalaya message [OPTIONS] <COMMAND>
- Exit code: 0

## Concepts
- CLI subcommand error handling
- himalaya email client

_Importance: 3 · Confidence: 1_
