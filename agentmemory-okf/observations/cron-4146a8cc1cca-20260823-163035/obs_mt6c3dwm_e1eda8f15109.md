---
type: file_edit
title: Update email-inbox-triage documentation
description: Patching SKILL.md with known limitations and best practices
resource: agentmemory://observation/obs_mt6c3dwm_e1eda8f15109
tags: ["headless automation", "GUI-dependency", "AppleScript", "IMAP", "cron job failure", "file_edit"]
timestamp: 2026-08-23T21:43:28.292260+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_163035
importance: 5
confidence: 1
---
# Summary

The documentation for the email-inbox-triage skill was updated to warn users about GUI-dependency issues. It highlights that AppleScript-based connectors fail in headless environments and suggests IMAP or Gmail API as alternatives.

## Facts
- GUI-dependent mail connectors (e.g., apple-mcp using AppleScript) hang or timeout when the host screen is locked or no GUI session is active.
- This failure mode specifically impacts headless/scheduled cron runs.
- Recommendation: Use headless sources like IMAP (via himalaya) or Gmail API for scheduled jobs to avoid silent triage failures.

## Concepts
- headless automation
- GUI-dependency
- AppleScript
- IMAP
- cron job failure

## Files
- `email-inbox-triage/SKILL.md`

_Importance: 5 · Confidence: 1_
