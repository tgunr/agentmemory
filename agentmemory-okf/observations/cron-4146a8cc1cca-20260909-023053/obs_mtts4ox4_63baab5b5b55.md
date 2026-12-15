---
type: CommandRun
title: Check himalaya configuration and last run timestamp
description: Verifying email client installation and triage schedule
resource: agentmemory://observation/obs_mtts4ox4_63baab5b5b55
tags: ["email triage", "CLI configuration", "himalaya", "commandrun"]
timestamp: 2026-09-09T07:31:05.123803+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_023053
importance: 3
confidence: 1
---
# Summary

The command checks for the existence of the himalaya CLI and lists configured email accounts. It also retrieves the timestamp of the last email triage operation from a local file to determine the frequency/timing of the workflow.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- Current himalaya account: 'default' using IMAP and SMTP
- Last email triage run recorded at 2026-09-09T07:01:33Z

## Concepts
- email triage
- CLI configuration
- himalaya

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 3 · Confidence: 1_
