---
type: discovery
title: himalaya CLI supports --json output flag
description: Checked envelope list help for JSON output option
resource: agentmemory://observation/obs_mxws1a25_b5eb04b7f58e
tags: ["himalaya CLI", "JSON output flag", "email envelope listing", "discovery"]
timestamp: 2026-12-21T04:30:33.773597+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

The himalaya email CLI supports a --json flag that outputs command results (including errors) as JSON strings. This is useful for programmatic parsing of email envelope listings in automated workflows.

## Facts
- Command: himalaya envelope list --help, filtered for "output" and "json"
- Flag --json enables JSON output for command data and errors
- Log output can be filtered with --log-level and appended via --log-file
- Exit code 0, no error

## Concepts
- himalaya CLI
- JSON output flag
- email envelope listing

_Importance: 3 · Confidence: 1_
