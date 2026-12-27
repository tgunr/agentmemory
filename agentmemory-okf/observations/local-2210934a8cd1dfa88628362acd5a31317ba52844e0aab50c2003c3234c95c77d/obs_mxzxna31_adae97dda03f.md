---
type: CommandRun
title: Read security alert emails via himalaya
description: Terminal command read Plex sign-in and Smithery security breach emails
resource: agentmemory://observation/obs_mxzxna31_adae97dda03f
tags: ["security breach", "email notification", "Plex sign-in", "Smithery API keys", "commandrun"]
timestamp: 2026-12-23T09:30:56.845719+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 7
confidence: 1
---
# Summary

A terminal command used himalaya to read two emails: a Plex sign-in alert for a new device (Plexamp) from Conroe, Texas, and a Smithery security notice disclosing unauthorized database access on December 16 that may have exposed account details, API keys, and connected service names. This matters because it reveals potential credential exposure for both a media account and a developer tooling platform.

## Facts
- Plex email (Dec 22, 2026): New sign-in from device Plexamp, location Conroe Texas (estimated), IP 98.96.55.218
- Smithery security notice (Dec 23, 2026): Unauthorized party accessed Smithery systems Dec 16, 12:30am-12:30pm Pacific, compromised database login holding account details
- Smithery exposed data may include email address, account name, API keys, and names of connected services; no evidence data was taken but cannot be ruled out
- Unauthorized access blocked as of Dec 16, 8:15pm Pacific; investigation ongoing

## Concepts
- security breach
- email notification
- Plex sign-in
- Smithery API keys

_Importance: 7 · Confidence: 1_
