---
type: CommandRun
title: himalaya message read failed on unknown --preview flag
description: Reading Gmail message 114902 via himalaya CLI
resource: agentmemory://observation/obs_mxytzaq7_e7db098a3c46
tags: ["himalaya CLI", "email client usage", "commandrun"]
timestamp: 2026-12-22T15:00:32.911422+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 3
confidence: 1
---
# Summary

The himalaya email client does not support a --preview flag for message read, causing the command to fail before fetching message 114902. The correct invocation omits --preview and uses the documented usage form.

## Facts
- Command: himalaya message read --account gmail --preview --no-headers 114902
- himalaya CLI rejected '--preview' as unexpected argument
- Supported usage: himalaya message read --account <NAME> <ID>
- Target message ID: 114902, account: gmail

## Concepts
- himalaya CLI
- email client usage

_Importance: 3 · Confidence: 1_
