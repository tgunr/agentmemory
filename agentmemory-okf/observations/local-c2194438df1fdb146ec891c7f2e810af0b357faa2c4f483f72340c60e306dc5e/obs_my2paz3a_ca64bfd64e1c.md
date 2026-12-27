---
type: CommandRun
title: himalaya envelope list rejects folder argument
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_my2paz3a_ca64bfd64e1c
tags: ["himalaya CLI", "email client", "command line arguments", "commandrun"]
timestamp: 2026-12-25T08:00:44.326768+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 3
confidence: 1
---
# Summary

The himalaya CLI was invoked to list email envelopes in the Gmail Spam folder, but the folder path "[Gmail]/Spam" was rejected as an unexpected argument by the envelope list subcommand, which does not accept positional folder arguments. The command completed with exit code 0 but produced a usage error message instead of listing envelopes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 "[Gmail]/Spam"
- Error output: unexpected argument '[Gmail]/Spam' found
- Exit code: 0 despite error message
- is_error: false, status: ok
- Tool call ID: call_a91a9f8ccaccc15dc964be98
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5

## Concepts
- himalaya CLI
- email client
- command line arguments

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
