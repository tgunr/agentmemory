---
type: file_write
title: Create mail monitor prompt file
description: Writing instructions for the hermes-mail-monitor task
resource: agentmemory://observation/obs_mxoozyom_f4ddc2cc16b2
tags: ["IMAP email monitoring", "himalaya CLI", "urgency classification", "prompt engineering", "file_write"]
timestamp: 2026-12-15T12:43:24.118858+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The system wrote a specialized prompt to /tmp/hermes-mail-monitor-prompt.txt to guide a mail monitoring task. The prompt defines specific filtering criteria, urgency scoring, and precise instructions for using the himalaya IMAP client or falling back to Mail.app.

## Facts
- File path: /tmp/hermes-mail-monitor-prompt.txt
- Mail source: himalaya (v2.1.0) located at /opt/homebrew/bin/himalaya
- Himalaya accounts: 'default' (iCloud davec@mac.com) and 'gmail' (davec@carltontc.com)
- Himalaya config location: ~/.config/himalaya/config.toml
- Fallback method: Mail.app local Envelope Index
- Logic requirement: Filter for urgency (replies, manager/family, deadlines) using an urgency classifier

## Concepts
- IMAP email monitoring
- himalaya CLI
- urgency classification
- prompt engineering

## Files
- `/tmp/hermes-mail-monitor-prompt.txt`

_Importance: 4 · Confidence: 1_
