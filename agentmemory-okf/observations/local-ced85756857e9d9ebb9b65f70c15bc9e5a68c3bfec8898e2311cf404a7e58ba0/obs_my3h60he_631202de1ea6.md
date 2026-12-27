---
type: CommandRun
title: Himalaya envelope list fails with unsupported --folder flag
description: Attempted to list emails in Junk and Spam folders via terminal
resource: agentmemory://observation/obs_my3h60he_631202de1ea6
tags: ["himalaya CLI", "email envelope listing", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T21:00:42.098423+00:00
source: agentmemory
session_id: local-ced85756857e9d9ebb9b65f70c15bc9e5a68c3bfec8898e2311cf404a7e58ba0
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to list envelopes in the Junk and Spam folders using himalaya with a --folder flag. The himalaya CLI does not support --folder for the envelope list subcommand, so both invocations failed with an argument error. The correct usage only accepts --account, meaning folder filtering is unsupported in this subcommand and must be handled differently.

## Facts
- Command: for f in Junk Spam; do echo "== default $f"; /opt/homebrew/bin/himalaya envelope list --account default --folder "$f" --page-size 10 2&>1 | head -15; done
- Tool: terminal, duration: 288ms, exit_code: 0, status: ok
- Error for both Junk and Spam: "unexpected argument '--folder' found"
- Correct usage per CLI: himalaya envelope list --account <NAME>
- Task ID: cron:4146a8cc1cca:24aead8c46b34493a1fa948384c2f231

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
