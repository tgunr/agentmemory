---
type: CommandRun
title: Terminal command failure: himalaya envelope list
description: Attempting to list envelopes for the default account
resource: agentmemory://observation/obs_mx91xudc_e2daf4498e74
tags: ["CLI help documentation", "himalaya email client", "envelope management", "commandrun"]
timestamp: 2026-12-04T14:01:21.408869+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 3
confidence: 1
---
# Summary

An attempt to list mail envelopes using the himalaya CLI failed. The command execution returned an error (exit 1), although the help documentation was successfully captured in the output.

## Facts
- The command `himalaya envelope list --help; himalaya envelope list --account default` failed with exit code 1.
- The `himalaya envelope list` command supports options for mailbox, pagination, recipient rendering, and backend selection (imap, jmap, gmail, etc.).
- The command output includes extensive help documentation for the `himalaya` CLI.

## Concepts
- CLI help documentation
- himalaya email client
- envelope management

_Importance: 3 · Confidence: 1_
