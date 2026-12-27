---
type: CommandRun
title: Read Plex sign-in alert email via himalaya CLI
description: Himalaya Gmail message 114926 read successfully
resource: agentmemory://observation/obs_mxztdtlz_849f27276528
tags: ["himalaya CLI email client", "email security notification", "Plex account sign-in alert", "commandrun"]
timestamp: 2026-12-23T07:31:37.127921+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read Gmail message 114926, returning a Plex security notification about a new Plexamp device sign-in from Conroe, Texas. The command completed successfully with exit code 0 in 848ms.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114926 2>&1 | sed -n '1,40p'
- Email from Plex <noreply@plex.tv> to davec@polymicro.net
- Subject: New sign-in to your Plex account
- Sign-in details: account tgunr, device Plexamp, location Conroe Texas, IP 98.96.55.218
- Exit code 0, no error, duration 848ms

## Concepts
- himalaya CLI email client
- email security notification
- Plex account sign-in alert

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
