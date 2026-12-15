---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list email envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxomf33a_3b10c97aec1c
tags: ["CLI argument error", "himalaya CLI", "email envelope management", "commandrun"]
timestamp: 2026-12-15T11:31:10.822092+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 3
confidence: 1
---
# Summary

The user attempted to list the first 120 email envelopes from the INBOX for both 'default' and 'gmail' accounts using the himalaya CLI. The command failed because the '--folder' argument is invalid for the 'envelope list' subcommand.

## Facts
- Command used: himalaya envelope list --account [NAME] --folder INBOX date [DATE]
- Error: unexpected argument '--folder' found
- himalaya CLI syntax for 'envelope list' does not support the '--folder' flag

## Concepts
- CLI argument error
- himalaya CLI
- email envelope management

_Importance: 3 · Confidence: 1_
