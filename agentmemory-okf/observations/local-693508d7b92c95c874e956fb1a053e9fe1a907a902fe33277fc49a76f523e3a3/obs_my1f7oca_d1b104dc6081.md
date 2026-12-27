---
type: CommandRun
title: Himalaya message read failed due to unsupported --preview flag
description: Attempt to preview Gmail message 114973 with the himalaya CLI
resource: agentmemory://observation/obs_my1f7oca_d1b104dc6081
tags: ["Himalaya CLI", "message read", "CLI argument validation", "Gmail account", "shell pipe with head", "commandrun"]
timestamp: 2026-12-24T10:30:28.090766+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

An automated mailbox command tried to read Gmail message 114973 using an unsupported `--preview` option. The himalaya CLI rejected the argument and printed its expected usage, so the message content was not retrieved. This is important for correcting future mailbox-automation commands.

## Facts
- Ran `/opt/homebrew/bin/himalaya message read --account gmail --preview 114973 2>&1 | head -50`.
- Himalaya returned `error: unexpected argument '--preview' found`.
- Himalaya suggested using `-- --preview` if `--preview` was intended as a value.
- Usage shown: `himalaya message read --account <NAME> <ID>`.
- The tool reported `exit_code` 0 and no error, although the command output contained the CLI usage error, likely because of the pipeline with `head`.
- Gmail message 114973 was not successfully read or previewed.

## Concepts
- Himalaya CLI
- message read
- CLI argument validation
- Gmail account
- shell pipe with head

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
