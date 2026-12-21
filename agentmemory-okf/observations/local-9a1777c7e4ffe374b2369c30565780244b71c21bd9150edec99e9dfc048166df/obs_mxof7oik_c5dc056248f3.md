---
type: CommandRun
title: List MailData directory timed out
description: 20s timeout exceeded listing V10 MailData
resource: agentmemory://observation/obs_mxof7oik_c5dc056248f3
tags: ["command timeout", "exit code 124", "macOS Mail data directory", "filesystem permissions", "background execution", "commandrun"]
timestamp: 2026-12-15T08:09:28.028825+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

The terminal tool attempted to list files in the macOS Mail V10 MailData directory but hit the 20-second timeout with exit code 124. This likely relates to restricted, slow, or permission-gated access to Mail data, and the command needs either a larger timeout or background execution to succeed.

## Facts
- Command: bash -c 'ls -l ~/Library/Mail/V10/MailData/ 2>&1 | head -80'
- Exit code 124 after 20s timeout; output was "[Command timed out after 20s]"
- Failure occurred in a cron task using the terminal tool; is_error was true
- Tool hint suggests raising timeout (foreground max 600s) or running with background=true and notify_on_complete=true

## Concepts
- command timeout
- exit code 124
- macOS Mail data directory
- filesystem permissions
- background execution

## Files
- `~/Library/Mail/V10/MailData/`

_Importance: 3 · Confidence: 1_
