---
type: CommandRun
title: Himalaya message read failed due to invalid --preview flag
description: Terminal command attempting to read email message 114951 from gmail account
resource: agentmemory://observation/obs_my08cezn_3d79e48c900f
tags: ["himalaya CLI", "email client", "command line arguments", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T14:30:25.763062+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to read email message 114951 from a Gmail account using the himalaya CLI, but it failed because --preview is not a supported flag for the message read subcommand. The error output was captured and piped through head, displaying the correct usage syntax. No message content was retrieved due to the invalid argument.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read 114951 --account gmail --preview 2&>1 | head -30
- Error: unexpected argument '--preview' found for himalaya message read
- Correct usage: himalaya message read --account <NAME> <ID>
- Exit code was 0 despite error output being captured
- Tool name: terminal, status: ok, is_error: false

## Concepts
- himalaya CLI
- email client
- command line arguments
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
