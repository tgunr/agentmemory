---
type: CommandRun
title: Himalaya CLI Help Discovery
description: Checking usage for himalaya message read
resource: agentmemory://observation/obs_mxp3ac3r_50701c07e2dd
tags: ["CLI help", "MIME parts", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T19:23:22.695512+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 2
confidence: 1
---
# Summary

The user attempted to read a specific Gmail message using the himalaya CLI but passed the --help flag to understand the command structure and options. This provides the necessary syntax for reading messages and handling attachments/raw content in future steps.

## Facts
- Command executed: himalaya message read --account gmail -m "[Gmail]/All Mail" 174651 --help
- The tool renders a header block (Date, From, To, Cc, Subject) and walks MIME parts
- MIME part IDs correspond to IDs used in 'attachments download'
- The --raw flag provides RFC 5322 bytes and --json flag provides parsed JSON

## Concepts
- CLI help
- MIME parts
- RFC 5322
- himalaya CLI

## Files
- `[Gmail]/All Mail`

_Importance: 2 · Confidence: 1_
