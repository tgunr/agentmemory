---
type: Error
title: Himalaya CLI IMAP Authentication Failure
description: Attempting to list envelopes via terminal command
resource: agentmemory://observation/obs_mxj20qbl_eae0cc07e79e
tags: ["IMAP authentication", "himalaya CLI", "AUTHENICATE PLAIN", "error"]
timestamp: 2026-12-11T14:01:17.889428+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 5
confidence: 1
---
# Summary

The attempt to list email envelopes using the Himalaya CLI failed due to invalid IMAP credentials for the default account. This prevents access to the mailbox and requires credential verification or update.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 --max-width 220
- Error: IMAP AUTHENTICATE PLAIN failed: NO Invalid credentials (Failure)
- The 'default' account in Himalaya is configured with incorrect credentials

## Concepts
- IMAP authentication
- himalaya CLI
- AUTHENICATE PLAIN

_Importance: 5 · Confidence: 1_
