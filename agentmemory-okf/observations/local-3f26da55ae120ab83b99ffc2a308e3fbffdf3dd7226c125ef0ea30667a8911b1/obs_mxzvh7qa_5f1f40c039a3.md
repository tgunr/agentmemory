---
type: CommandRun
title: Himalaya envelope list command failed with unexpected argument error
description: Terminal command execution returned exit code 2
resource: agentmemory://observation/obs_mxzvh7qa_5f1f40c039a3
tags: ["Himalaya CLI", "terminal command error", "invalid command-line argument", "commandrun"]
timestamp: 2026-12-23T08:30:14.626626+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 4
confidence: 1
---
# Summary

A terminal command using the Himalaya CLI to list email envelopes failed because the --folder argument is not recognized by the envelope list subcommand. The process exited with code 2 after 233ms, displaying usage information that only --account is accepted.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1
- Error: unexpected argument '--folder' found
- Exit code: 2, duration: 233ms
- himalaya envelope list only accepts --account <NAME>

## Concepts
- Himalaya CLI
- terminal command error
- invalid command-line argument

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
