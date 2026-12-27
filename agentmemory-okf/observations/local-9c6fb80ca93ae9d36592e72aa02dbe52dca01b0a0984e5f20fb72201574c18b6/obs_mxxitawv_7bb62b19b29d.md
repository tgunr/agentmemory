---
type: CommandRun
title: Himalaya Gmail envelope list executed successfully
description: Terminal command listing 5 Gmail envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxxitawv_7bb62b19b29d
tags: ["himalaya CLI", "Gmail envelope listing", "email CLI", "commandrun"]
timestamp: 2026-12-21T17:00:11.263825+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list the 5 most recent Gmail envelopes. It completed successfully with exit code 0, returning a table of email metadata including IDs, flags, subjects, senders, dates, and sizes for messages from Hermes Agent, Nextdoor, and Google Payments.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 5 2>&1 | head -20
- Exit code 0, status ok, duration 779ms, no error
- Retrieved 5 email envelopes from Gmail account
- Subjects include Re: Hermes Agent, Nextdoor notification, Google Payments receipts

## Concepts
- himalaya CLI
- Gmail envelope listing
- email CLI

_Importance: 3 · Confidence: 1_
