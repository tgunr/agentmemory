---
type: CommandRun
title: Search Gmail for test emails
description: Running himalaya envelope search across multiple mailboxes
resource: agentmemory://observation/obs_mxox1cnb_e8a14c12485a
tags: ["himalaya CLI", "IMAP search", "shell scripting", "commandrun"]
timestamp: 2026-12-15T16:28:25.799728+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

The user executed a shell loop using the himalaya CLI to search for specific test emails across Gmail folders. This was done to verify mail delivery/subject patterns for macOS local hostnames.

## Facts
- Command searched '[Gmail]/All Mail', '[Gmail]/Sent Mail', and 'INBOX' for subject 'mail test'.
- Found 2 messages in '[Gmail]/All Mail' related to 'macOS mail test pro.local' and 'macOS mail test Mini.local'.
- Found 2 matching messages in '[Gmail]/Sent Mail'.
- No matching messages found in 'INBOX'.

## Concepts
- himalaya CLI
- IMAP search
- shell scripting

_Importance: 3 · Confidence: 1_
