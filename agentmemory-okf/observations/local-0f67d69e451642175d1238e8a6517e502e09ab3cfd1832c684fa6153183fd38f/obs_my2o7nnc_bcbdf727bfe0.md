---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: terminal command listing recent Gmail envelopes
resource: agentmemory://observation/obs_my2o7nnc_bcbdf727bfe0
tags: ["himalaya CLI", "Gmail envelope listing", "email table output", "commandrun"]
timestamp: 2026-12-25T07:30:09.912226+00:00
source: agentmemory
session_id: local-0f67d69e451642175d1238e8a6517e502e09ab3cfd1832c684fa6153183fd38f
importance: 3
confidence: 1
---
# Summary

The agent executed a himalaya CLI command to list Gmail email envelopes, retrieving a page of 20 messages. The output shows a table of recent emails dominated by "Re: Hermes Agent" threads from davec@mac.com, alongside newsletters and digests. The command completed successfully in 827ms with no errors.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Task ID: cron:4146a8cc1cca:24072145036641618c85e9369e3ec88f, duration: 827ms, status: ok, no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple emails from davec@mac.com with subject "Re: Hermes Agent" dated 2026-12-24 to 2026-12-25
- Other senders include Quora Digest, Ground News, Kilo, MyMiniFactory, and Jean-Christophe Helary
- Message sizes range from 7.71 KiB to 101.26 KiB

## Concepts
- himalaya CLI
- Gmail envelope listing
- email table output

_Importance: 3 · Confidence: 1_
