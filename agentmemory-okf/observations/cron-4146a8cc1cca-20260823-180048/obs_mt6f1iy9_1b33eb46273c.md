---
type: decision
title: Constraint: Headless Mail Source Requirements
description: Requirement for cron-based email triage
resource: agentmemory://observation/obs_mt6f1iy9_1b33eb46273c
tags: ["headless mail source", "cron job constraints", "AppleEvent error -1712", "IMAP", "Gmail API", "decision"]
timestamp: 2026-08-23T23:06:00.366399+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_180048
importance: 7
confidence: 1
---
# Summary

Defined strict technical constraints for automated email triage to prevent failures caused by GUI-dependent AppleScript execution in headless/cron environments. This ensures the agent selects appropriate protocols (IMAP/Gmail API) rather than attempting unreliable AppleScript automation.

## Facts
- Scheduled/cron email-inbox-triage MUST use a headless mail source (himalaya IMAP or google-workspace Gmail API).
- apple-mcp Mail.app (AppleScript) is unsuitable for cron due to AppleEvent error -1712 during locked/no-GUI sessions.
- If only apple-mcp is available, the agent must report the blocker and suggest himalaya/google-workspace instead of attempting a GUI read.

## Concepts
- headless mail source
- cron job constraints
- AppleEvent error -1712
- IMAP
- Gmail API

_Importance: 7 · Confidence: 1_
