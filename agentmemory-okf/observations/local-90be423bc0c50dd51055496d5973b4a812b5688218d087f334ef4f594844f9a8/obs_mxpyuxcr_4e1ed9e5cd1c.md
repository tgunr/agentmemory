---
type: CommandRun
title: Search Gmail for verification emails
description: Using himalaya envelope search command
resource: agentmemory://observation/obs_mxpyuxcr_4e1ed9e5cd1c
tags: ["himalaya cli", "email search", "account verification", "Google Business Profile", "commandrun"]
timestamp: 2026-12-16T10:07:11.451480+00:00
source: agentmemory
session_id: local-90be423bc0c50dd51055496d5973b4a812b5688218d087f334ef4f594844f9a8
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command via himalaya to search for Gmail messages containing the subject "verification". The search returned a single email from Google Business Profile regarding account verification for Carlton Crafted.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 5 --json "subject \"verification\""
- Found one relevant envelope with ID 114536
- Subject: "Further account verification is required for Carlton Crafted"
- Sender: Google Business Profile (businessprofile-noreply@google.com)
- Recipient: davec@carltontc.com
- Date: 2026-12-15T13:37:25-08:00

## Concepts
- himalaya cli
- email search
- account verification
- Google Business Profile

_Importance: 3 · Confidence: 1_
