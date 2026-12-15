---
type: FileRead
title: Read hermes-okf-mirror.sh script
description: Analyzing the nightly Hermes conversation export script
resource: agentmemory://observation/obs_mx1m05jp_a8ac7d0890df
tags: ["bash scripting", "data mirroring", "automated backup", "cron job", "Markdown export", "fileread"]
timestamp: 2026-11-29T09:00:52.117663+00:00
source: agentmemory
session_id: local-cd97a2fbf403d9c6f18cb59b0b2c99b382e3a13ef868e5bf66acc547a3f4cdd3
importance: 3
confidence: 1
---
# Summary

The user read the contents of the hermes-okf-mirror.sh shell script. This script automates the process of converting SQLite-based Hermes sessions into plain text Markdown files for mirroring and archiving.

## Facts
- The script /Users/davec/.hermes/scripts/hermes-okf-mirror.sh performs a nightly export of Hermes conversations.
- It executes a Python script: /Users/davec/.hermes/scripts/hermes_conversation_export.py
- Output is written to /Users/davec/data/hermes-okf/bundle as individual .md files.
- The script logs session count and size to /Users/davec/data/hermes-okf/mirror.log.
- A dated .tar.gz archive is created in the log directory if it doesn't exist.

## Concepts
- bash scripting
- data mirroring
- automated backup
- cron job
- Markdown export

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/.hermes/scripts/hermes_conversation_export.py`
- `/Users/davec/data/hermes-okf/bundle`

_Importance: 3 · Confidence: 1_
