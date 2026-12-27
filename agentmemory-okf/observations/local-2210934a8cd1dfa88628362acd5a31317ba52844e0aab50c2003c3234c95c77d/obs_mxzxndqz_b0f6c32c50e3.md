---
type: CommandRun
title: himalaya message export subcommand unrecognized
description: Terminal command attempted to export email message 369972 via himalaya CLI
resource: agentmemory://observation/obs_mxzxndqz_b0f6c32c50e3
tags: ["himalaya CLI", "email message export", "unrecognized subcommand error", "commandrun"]
timestamp: 2026-12-23T09:31:01.595362+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to export email message 369972 using the himalaya CLI with the `export` subcommand, but himalaya message does not recognize `export`. The command returned a usage error indicating only [OPTIONS] are supported, suggesting the export feature may require a different subcommand or is unavailable in this version of himalaya.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya message export --account default 369972 piped through python3 HTML cleanup
- Error returned: unrecognized subcommand 'export'; Usage: himalaya message [OPTIONS]
- Exit code: 0, duration: 295ms, status: ok
- Tool call ID: call_94371ca8dcfa9b0bf1cec36c
- Task ID: cron:4146a8cc1cca:64b43af6741c48659877a248f446f5db

## Concepts
- himalaya CLI
- email message export
- unrecognized subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
