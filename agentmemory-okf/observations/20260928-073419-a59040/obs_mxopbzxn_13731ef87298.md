---
type: file_edit
title: Update email-inbox-triage skill documentation
description: Enhanced troubleshooting steps for mail source verification
resource: agentmemory://observation/obs_mxopbzxn_13731ef87298
tags: ["troubleshooting", "cron job configuration", "himalaya IMAP", "headless mail source", "absolute path execution", "file_edit"]
timestamp: 2026-12-15T12:52:45.611554+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The email-inbox-triage skill documentation was patched to include more robust troubleshooting for headless mail sources. This helps prevent false negatives in automated cron jobs by accounting for PATH issues and specific connector behaviors.

## Facts
- Added instruction to verify mail sources before declaring them missing.
- Recommended checking OAuth connectors and GUI-only connectors.
- Advised using absolute paths (e.g., /opt/homebrew/bin/himalaya) for cron jobs if PATH is missing.
- Suggested running 'himalaya --version' and 'envelope list' for verification.

## Concepts
- troubleshooting
- cron job configuration
- himalaya IMAP
- headless mail source
- absolute path execution

_Importance: 4 · Confidence: 1_
