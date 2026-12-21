---
type: CommandRun
title: himalaya message show fails: unrecognized subcommand
description: Attempted to view email ID 112093 via himalaya CLI
resource: agentmemory://observation/obs_mtqcwu4w_b637719fbe4a
tags: ["himalaya CLI", "email client command line", "CLI subcommand error", "himalaya message show", "commandrun"]
timestamp: 2026-09-06T22:01:45.868814+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 2
confidence: 1
---
# Summary

The agent tried to read an email with the himalaya CLI using the `message show` subcommand, but this version of himalaya does not support `show` under `message`. The command must be corrected (e.g., check `himalaya message --help` for the valid subcommand such as `read` or `message read`) before email content can be retrieved.

## Facts
- Command run: himalaya message show --account default 112093 2>&1 (timeout 60s)
- Error output: "error: unrecognized subcommand 'show'"
- Usage hint: himalaya message [OPTIONS] <COMMAND>, suggests --help
- Reported exit_code was 0 despite the error text

## Concepts
- himalaya CLI
- email client command line
- CLI subcommand error
- himalaya message show

_Importance: 2 · Confidence: 1_
