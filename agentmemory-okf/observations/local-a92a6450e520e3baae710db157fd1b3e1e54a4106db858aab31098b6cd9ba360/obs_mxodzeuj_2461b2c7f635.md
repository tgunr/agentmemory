---
type: FileRead
title: Read email triage state
description: Checking email-inbox-triage.state.json for latest run status
resource: agentmemory://observation/obs_mxodzeuj_2461b2c7f635
tags: ["IMAP timeout", "OpenDirectory wedge", "resolver issue", "read-only fallback", "coverage gap", "fileread"]
timestamp: 2026-12-15T07:35:02.635288+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 6
confidence: 1
---
# Summary

The triage state indicates a significant system issue where IMAP connections and the local `date` command are hanging due to a resolver/OpenDirectory wedge. The process has reverted to a read-only fallback using Mail.app local stores, resulting in a coverage gap for new messages since 21:59 CST.

## Facts
- Last successful run was 2026-12-15T07:00:00Z
- IMAP (himalaya) is hanging for both default and gmail accounts (timeout rc124)
- Local `date` command is hanging due to a resolver/OpenDirectory wedge
- System fell back to Mail.app local store read-only mode
- Coverage gap exists for all server arrivals after 21:59 CST Dec 14
- Highest IDs seen: default (368909), gmail (114498)

## Concepts
- IMAP timeout
- OpenDirectory wedge
- resolver issue
- read-only fallback
- coverage gap

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 6 · Confidence: 1_
