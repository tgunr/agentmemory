---
type: Error
title: himalaya CLI commands fail with unrecognized subcommands and arguments
description: Terminal command execution for email folder and envelope listing
resource: agentmemory://observation/obs_mxvoeb20_cc6f302336b1
tags: ["CLI email client", "himalaya", "command-line argument parsing", "error"]
timestamp: 2026-12-20T10:00:56.951115+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 3
confidence: 1
---
# Summary

The user attempted to use himalaya CLI to list email folders and envelopes across default and gmail accounts, but all commands failed due to unrecognized subcommands and unexpected arguments. This suggests the installed himalaya version has a different CLI interface than expected, or the subcommand names and flags are incorrect for this version.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default returned "error: unrecognized subcommand 'folder'"
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 10 returned "error: unexpected argument '--folder' found"
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder '[Gmail]/Spam' --page-size 10 returned "error: unexpected argument '--folder' found"
- All three himalaya subcommands failed, indicating version mismatch or incorrect CLI syntax
- Exit code was 0 despite error output on stderr
- Accounts involved: default, gmail
- Binary path: /opt/homebrew/bin/himalaya

## Concepts
- CLI email client
- himalaya
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
