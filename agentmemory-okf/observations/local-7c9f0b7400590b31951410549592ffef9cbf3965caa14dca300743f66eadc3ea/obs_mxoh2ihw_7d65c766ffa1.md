---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list email envelopes for specific dates
resource: agentmemory://observation/obs_mxoh2ihw_7d65c766ffa1
tags: ["CLI argument error", "himalaya CLI", "email envelope management", "commandrun"]
timestamp: 2026-12-15T09:01:26.180684+00:00
source: agentmemory
session_id: local-7c9f0b7400590b31951410549592ffef9cbf3965caa14dca300743f66eadc3ea
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes in the INBOX folder for two specific dates using the himalaya CLI. The command failed because the '--folder' argument is invalid for the 'envelope list' subcommand.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX "date ..."
- Error: unexpected argument '--folder' found
- The himalaya CLI does not support the --folder flag for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya CLI
- email envelope management

_Importance: 3 · Confidence: 1_
