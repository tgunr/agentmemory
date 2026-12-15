---
type: FileRead
title: Read Craigslist Alert Email
description: Inspecting .emlx file from Mail inbox
resource: agentmemory://observation/obs_mxo7u68h_b1ec594bda74
tags: ["email headers", "DKIM", "DMARC", "BIMI", "emlx", "fileread"]
timestamp: 2026-12-15T04:43:00.497729+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 2
confidence: 1
---
# Summary

The agent read a specific .emlx file from the local Mail application data. This provides the raw header and content of a Craigslist search alert email.

## Facts
- The email is a Craigslist Search Alert from alerts@craigslist.org.
- The recipient is davec@mac.com.
- Email authentication (SPF, DKIM, DMARC) passed successfully.
- BIMI indicator is present and valid for craigslist.org.

## Concepts
- email headers
- DKIM
- DMARC
- BIMI
- emlx

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252902.emlx`

_Importance: 2 · Confidence: 1_
