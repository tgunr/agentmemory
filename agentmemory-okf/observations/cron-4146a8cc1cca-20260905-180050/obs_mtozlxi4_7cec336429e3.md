---
type: Error
title: himalaya message get fails: unrecognized subcommand
description: Attempt to read email ID 112045 via himalaya CLI failed due to wrong subcommand
resource: agentmemory://observation/obs_mtozlxi4_7cec336429e3
tags: ["himalaya CLI", "email CLI", "CLI subcommand error", "error"]
timestamp: 2026-09-05T23:01:35.814884+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 2
confidence: 1
---
# Summary

The agent tried to fetch email message ID 112045 from the default account using the himalaya CLI, but the 'get' subcommand does not exist in this himalaya version. The next step is to check 'himalaya message --help' and use the correct read/list subcommand (likely 'read' or 'show') to retrieve the message.

## Facts
- Command run: himalaya message get --account default 112045 (timeout 30)
- Output: "error: unrecognized subcommand 'get'"
- CLI tip suggests a similar subcommand: 'edit'
- Usage shown: himalaya message [OPTIONS] <COMMAND>; suggests using --help
- exit_code reported as 0 despite the error message in output

## Concepts
- himalaya CLI
- email CLI
- CLI subcommand error

_Importance: 2 · Confidence: 1_
