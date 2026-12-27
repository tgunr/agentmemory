---
type: Error
title: Himalaya CLI rejects --preview flag on message read
description: Attempted to read Gmail message 114903 with unsupported --preview flag
resource: agentmemory://observation/obs_mxytzah0_3a9e619decad
tags: ["himalaya CLI", "email message read", "command-line usage error", "error"]
timestamp: 2026-12-22T15:00:32.580944+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 3
confidence: 1
---
# Summary

The terminal command attempted to read Gmail message 114903 using himalaya with --preview and --no-headers flags, but --preview is not a supported argument for `himalaya message read`. The CLI returned a usage hint indicating only --account and <ID> are accepted. The --no-headers flag may also be unsupported.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail --preview --no-headers 114903
- Error: unexpected argument '--preview' found
- Correct usage: himalaya message read --account <NAME> <ID>
- Message ID targeted: 114903
- Account: gmail

## Concepts
- himalaya CLI
- email message read
- command-line usage error

_Importance: 3 · Confidence: 1_
