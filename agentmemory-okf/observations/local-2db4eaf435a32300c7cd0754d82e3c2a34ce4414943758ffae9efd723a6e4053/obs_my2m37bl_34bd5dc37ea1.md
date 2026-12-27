---
type: CommandRun
title: himalaya Gmail search found past-due billing emails
description: Searched Gmail via terminal for billing account alerts from Google Cloud
resource: agentmemory://observation/obs_my2m37bl_34bd5dc37ea1
tags: ["himalaya email CLI", "Gmail envelope search", "billing account past due alert", "commandrun"]
timestamp: 2026-12-25T06:30:42.897739+00:00
source: agentmemory
session_id: local-2db4eaf435a32300c7cd0754d82e3c2a34ce4414943758ffae9efd723a6e4053
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search a Gmail account for billing-related messages. Two flagged emails were returned, both from Google Cloud Platform/Firebase/APIs warning that billing account 0195AE-0A2C7D-ECD4BC is past due or has invalid payment information, dated December 21 and 24, 2026.

## Facts
- Tool: terminal running /opt/homebrew/bin/himalaya envelope search --account gmail
- Search queries: subject "billing account" (page-size 15) and from google.com and subject "Action required" (page-size 10)
- Found 2 matching emails: IDs 114993 (2026-12-24) and 114842 (2026-12-21)
- Subject: "Action required: your billing account 0195AE-0A2C7D-ECD4BC is past due or has invalid payment information."
- Sender: Google Cloud Platform, Firebase, and APIs; Size: 20.24 KiB each
- Exit code 0, no error, duration 1422 ms

## Concepts
- himalaya email CLI
- Gmail envelope search
- billing account past due alert

_Importance: 2 · Confidence: 1_
