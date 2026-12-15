---
type: Search
title: Search cron job configurations and state
description: Searching for email inbox triage patterns in cron directory
resource: agentmemory://observation/obs_mxoc77jv_d3a332767cac
tags: ["cron job configuration", "state management", "email triage", "urgency classifier", "search"]
timestamp: 2026-12-15T06:45:07.195255+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 4
confidence: 1
---
# Summary

The search identified configuration and state files for the email inbox triage cron job. This reveals the job's logic (urgency classification) and its most recent execution history in the .hermes/cron directory.

## Facts
- Found jobs.json containing an 'email-inbox-triage' skill with a prompt for urgent mail filtering.
- Detected 'email-inbox-triage.state.json' with last run timestamp 2026-12-15T04:45:00Z.
- The email-inbox-triage job is configured to scan for messages needing replies today, from manager/family, or deadlines.

## Concepts
- cron job configuration
- state management
- email triage
- urgency classifier

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/email-triage-lastrun`

_Importance: 4 · Confidence: 1_
