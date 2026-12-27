---
type: CommandRun
title: Launch Hermes.app background process with custom PATH
description: macOS Hermes executable run from terminal with /tmp/sshbin prioritized in PATH
resource: agentmemory://observation/obs_mtdavxr4_f19438ec31d4
tags: ["background process", "macOS app bundle execution", "PATH manipulation", "SSH wrapper/interception", "commandrun"]
timestamp: 2026-08-28T18:44:04.382030+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A background terminal process was launched to run the Hermes macOS application executable directly from its bundle's MacOS directory. The PATH was modified to put /tmp/sshbin first, suggesting SSH interception or wrapping behavior, and all output is logged to /tmp/hermes-app.log. Since notify_on_complete was not set, the process runs silently and must be polled or waited on manually to learn its outcome.

## Facts
- Command executed: rm -f /tmp/ssh-wrap.log; cd /Applications/Hermes.app/Contents/MacOS; PATH="/tmp/sshbin:/usr/bin:/bin:/usr/sbin:/sbin" ./Hermes >/tmp/hermes-app.log 2>&1
- Process started in background with PID 7171 and session ID proc_a9e542cce3d3
- Custom PATH prioritizes /tmp/sshbin before standard system directories
- Application stdout/stderr redirected to /tmp/hermes-app.log
- /tmp/ssh-wrap.log was removed before launching the app
- Command was flagged for delete in root path and auto-approved by smart approval
- Background=true without notify_on_complete=true means the process runs silently with no exit notification

## Concepts
- background process
- macOS app bundle execution
- PATH manipulation
- SSH wrapper/interception

## Files
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hermes-app.log`
- `/tmp/ssh-wrap.log`
- `/tmp/sshbin`

_Importance: 5 · Confidence: 1_
