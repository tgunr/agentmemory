---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 40 --json
resource: agentmemory://observation/obs_mxynjoq5_0c4bcf72509a
tags: ["himalaya CLI", "email envelope listing", "Gmail API integration", "commandrun"]
timestamp: 2026-12-22T12:00:26.861755+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list up to 40 Gmail envelopes in JSON format using the himalaya CLI. The command succeeded, returning email metadata such as IDs, subjects, senders, recipients, dates, sizes, and flags. This appears to be part of an email monitoring or ingestion workflow for the Hermes agent system.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40 --json 2&>1 | head -c 20000
- Status: ok, duration 1312ms, no error
- Task ID: cron:4146a8cc1cca:649f42cc5e2a4da5b25fbdb7e859b5d7
- Output contained JSON array of email envelopes including subjects "Re: Hermes Agent", "The Daily Ground Dec 21st", and Quora digests
- Emails were from senders davec@mac.com, Quora Digest, and Ground News to davec@polymicro.net and polymicro@gmail.com

## Concepts
- himalaya CLI
- email envelope listing
- Gmail API integration

_Importance: 4 · Confidence: 1_
