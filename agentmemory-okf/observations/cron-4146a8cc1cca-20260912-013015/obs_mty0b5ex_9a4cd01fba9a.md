---
type: CommandRun
title: Failed email envelope search with himalaya
description: Attempting to list emails by folder and date, and checking unread status
resource: agentmemory://observation/obs_mty0b5ex_9a4cd01fba9a
tags: ["IMAP protocol", "CLI query syntax", "email envelope", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T06:31:08.071490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_013015
importance: 4
confidence: 1
---
# Summary

The attempt to list emails from the INBOX for a specific date failed because the himalaya query syntax is incorrect. Additionally, the IMAP client encountered warnings regarding missing response fields and untagged status responses during the unread check.

## Facts
- The command `himalaya envelope list --account default -s 100 folder INBOX date 2026-09-12` failed due to a syntax error.
- Error message indicates the parser expected `from` or `flag` instead of `date` in that position.
- IMAP warnings detected: missing `text` in response and missing required `UNSEEN OK` untagged response.
- HIGHESTMODSEQ is 15432163.

## Concepts
- IMAP protocol
- CLI query syntax
- email envelope
- himalaya CLI

_Importance: 4 · Confidence: 1_
