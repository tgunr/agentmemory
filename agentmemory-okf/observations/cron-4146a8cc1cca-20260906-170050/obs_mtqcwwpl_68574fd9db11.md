---
type: CommandRun
title: himalaya envelope list query parse error
description: CLI flag --page misinterpreted as search query token
resource: agentmemory://observation/obs_mtqcwwpl_68574fd9db11
tags: ["CLI argument parsing", "himalaya email client", "query language parsing", "commandrun"]
timestamp: 2026-09-06T22:01:49.203159+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 3
confidence: 1
---
# Summary

The himalaya CLI envelope list command failed because the `--page 2` pagination flag was parsed as part of the search query rather than as a CLI option. The query language parser rejected `--page` as an unexpected token after the date expression. The overall command exited 0 only because `|| true` masked the failure.

## Facts
- Command: himalaya envelope list --account default date 2026-09-06 --page 2
- Error: cannot parse search emails query `date 2026-09-06 --page 2`
- Query parser expected `and`, `or`, or end of input after `date 2026-09-06`
- Exit code was 0 due to `|| true` error suppression

## Concepts
- CLI argument parsing
- himalaya email client
- query language parsing

_Importance: 3 · Confidence: 1_
