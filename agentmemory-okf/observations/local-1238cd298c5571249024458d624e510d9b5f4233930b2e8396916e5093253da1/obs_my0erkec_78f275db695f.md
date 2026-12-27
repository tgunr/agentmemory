---
type: CommandRun
title: himalaya CLI version check and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_my0erkec_78f275db695f
tags: ["himalaya email CLI", "envelope list", "IMAP/JMAP email access", "macOS aarch64", "commandrun"]
timestamp: 2026-12-23T17:30:10.308669+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to verify the himalaya CLI version and list email envelopes from the default account. The command succeeded, confirming himalaya v2.1.0 with IMAP/JMAP/Gmail/MS Graph support, and returned a page of 14 envelopes all dated December 23, 2026.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- envelope list --account default --page-size 15 returned exit code 0 with 14 visible rows
- Email IDs listed range from 370081 down to 370066 (ID 370067 not shown)
- Most recent emails dated 2026-12-23 between 14:20+00:00 and 17:03+00:00
- Senders include support@filefinity.com (multiple), Adapty Team, Atomm, Conservative HQ, Product Hunt Daily, and others

## Concepts
- himalaya email CLI
- envelope list
- IMAP/JMAP email access
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
