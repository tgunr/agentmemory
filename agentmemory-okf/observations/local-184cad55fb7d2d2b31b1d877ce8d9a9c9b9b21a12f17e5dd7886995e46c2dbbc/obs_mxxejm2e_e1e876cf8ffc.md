---
type: CommandRun
title: Himalaya folder listing failed: --folder unsupported
description: Attempted to list Junk and Gmail Spam folders via himalaya envelope list.
resource: agentmemory://observation/obs_mxxejm2e_e1e876cf8ffc
tags: ["himalaya CLI", "mail folder enumeration", "command-line argument error", "shell pipeline exit status", "commandrun"]
timestamp: 2026-12-21T15:00:40.694775+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

A terminal command tried to list Junk for the default account and Spam for the Gmail account using himalaya envelope list with --folder. The CLI rejected --folder as an unexpected argument, so neither folder listing succeeded. Because output was piped through tail, the overall exit code was 0 and the failure was hidden.

## Facts
- Terminal command used /opt/homebrew/bin/himalaya envelope list with a 120-second timeout and completed with status ok and no error_message.
- The command tried to list the Junk folder for account default and the [Gmail]/Spam folder for account gmail, piping output through tail -14.
- Both himalaya calls returned error: unexpected argument '--folder' found.
- Himalaya usage printed shows envelope list requires --account NAME, without a --folder option in this invocation.
- The shell pipeline reported exit_code 0, so the command failure was masked by the pipeline exit status and no folder listings were returned.

## Concepts
- himalaya CLI
- mail folder enumeration
- command-line argument error
- shell pipeline exit status

_Importance: 2 · Confidence: 1_
