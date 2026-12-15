---
type: discovery
title: Explore Hermes skills and triage-related files
description: Scanning ~/.hermes directory for specific agent skills and configuration
resource: agentmemory://observation/obs_mtrb6c2m_21d9969b9ccb
tags: ["agent skills", "email triage", "error classification", "file discovery", "discovery"]
timestamp: 2026-09-07T14:00:55.964002+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_090042
importance: 3
confidence: 1
---
# Summary

The agent performed a filesystem discovery to locate files related to 'urgency', 'classifier', and 'email-triage'. This was done to understand the existing infrastructure for email processing and error classification within the Hermes environment.

## Facts
- Directory ~/.hermes/skills/ contains numerous agent skill directories including 'email' and 'hermes-agent'.
- Found email triage state files at ~/.hermes/email-triage-state.json and ~/.hermes/cron/email-triage-state.json.
- Found an error classifier script at ~/.hermes/hermes-agent/agent/error_classifier.py.
- Identified a .curator_ledger.jsonl file in the root of ~/.hermes.

## Concepts
- agent skills
- email triage
- error classification
- file discovery

## Files
- `~/.hermes/email-triage-state.json`
- `~/.hermes/hermes-agent/agent/error_classifier.py`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/.curator_ledger.jsonl`

_Importance: 3 · Confidence: 1_
