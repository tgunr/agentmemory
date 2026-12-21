---
type: CommandRun
title: Himalaya send failed: IMAP folder does not exist
description: Attempting to send /tmp/backup-report.eml via himalaya template send; errors surfaced but pipeline reported success.
resource: agentmemory://observation/obs_mu2tggqs_88206257a02f
tags: ["Himalaya CLI", "IMAP email sending", "pipeline exit status masking", "template send", "commandrun"]
timestamp: 2026-09-15T15:18:09.598775+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 4
confidence: 1
---
# Summary

An attempted email send from a backup report failed because the target IMAP folder could not be found. The pipeline's final grep masked the himalaya failure with a zero exit status, so success should not be assumed without checking the actual command status.

## Facts
- The command read /tmp/backup-report.eml and piped it to himalaya template send with stderr merged.
- Himalaya returned an error chain: cannot add IMAP message, cannot resolve IMAP task, and unexpected NO response: Folder doesn't exist. (Failure).
- Tool output reported exit_code 0 and echoed rc=0, but that status reflects the final grep in the pipeline rather than himalaya.
- Himalaya suggested running with --debug or --trace for more logs.

## Concepts
- Himalaya CLI
- IMAP email sending
- pipeline exit status masking
- template send

## Files
- `/tmp/backup-report.eml`

_Importance: 4 · Confidence: 1_
