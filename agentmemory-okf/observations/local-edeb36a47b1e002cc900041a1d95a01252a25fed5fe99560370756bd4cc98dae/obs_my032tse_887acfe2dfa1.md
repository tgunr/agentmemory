---
type: CommandRun
title: Remote himalaya email search finds RESOVANTIS MATERIALS message
description: SSH to mini.local, searched Gmail via himalaya CLI
resource: agentmemory://observation/obs_my032tse_887acfe2dfa1
tags: ["himalaya email CLI", "SSH remote command execution", "Gmail IMAP envelope search", "commandrun"]
timestamp: 2026-12-23T12:03:00.302937+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 3
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local, using the himalaya CLI to search Gmail for messages related to "resovantis". The sender-based search returned nothing, but a subject-based search located one message from "Link" about RESOVANTIS MATERIALS, dated December 21, 2026. The operation succeeded with no errors.

## Facts
- Executed SSH command to mini.local running himalaya envelope search against Gmail account
- First search "from resovantis" in "[Gmail]/All Mail" returned zero results
- Second search "subject Resovantis" found email ID 175382 from "Link", subject "Meet Link, the smarter wallet you used at RESOVANTIS MATERIALS"
- Found email dated 2026-12-21 17:52+00:00, size 106.48 KiB, FLAGS set to "*"
- Command completed with exit_code 0, duration 1675ms, no errors

## Concepts
- himalaya email CLI
- SSH remote command execution
- Gmail IMAP envelope search

_Importance: 3 · Confidence: 1_
