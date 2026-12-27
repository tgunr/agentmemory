---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing recent email headers from Gmail account
resource: agentmemory://observation/obs_my2padho_c08f3ec2f591
tags: ["email CLI", "himalaya", "envelope listing", "Gmail", "commandrun"]
timestamp: 2026-12-25T08:00:16.332287+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 20 most recent email envelopes from a Gmail account. The output shows a threaded table dominated by "Re: Hermes Agent" replies from davec@mac.com, mixed with newsletters and digests. The command completed successfully in 1.345 seconds with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | head -40
- Tool: terminal; status: ok; duration: 1345 ms; no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most messages are "Re: Hermes Agent" threads from davec@mac.com dated 2026-12-24 to 2026-12-25
- Other senders include Quora Digest, Ground News, Jean-Christophe Helary, Kilo, MyMiniFactory
- Message IDs range from 115012 to 115030; flagged messages marked with *

## Concepts
- email CLI
- himalaya
- envelope listing
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
