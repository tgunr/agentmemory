---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Terminal command listing recent emails from Gmail account
resource: agentmemory://observation/obs_my3zdvft_6a683afb261b
tags: ["email CLI", "himalaya", "Gmail", "commandrun"]
timestamp: 2026-12-26T05:30:41.897697+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the most recent 45 email envelopes from a Gmail account. The output shows a mix of Apple account security emails, ongoing "Hermes Agent" correspondence from davec@mac.com, and a Ground News digest, all retrieved successfully without errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 45 2>&1 | tail -50
- Status: ok, no error, duration 693 ms
- Task ID: cron:4146a8cc1cca:0d436408e8a44a3fba8328beb6696842
- Output includes Apple password-reset/unlock emails, Re: Hermes Agent threads from davec@mac.com, and a Ground News digest
- Most recent email ID 115081 from Apple dated 2026-12-26 04:32+00:00

## Concepts
- email CLI
- himalaya
- Gmail

_Importance: 3 · Confidence: 1_
