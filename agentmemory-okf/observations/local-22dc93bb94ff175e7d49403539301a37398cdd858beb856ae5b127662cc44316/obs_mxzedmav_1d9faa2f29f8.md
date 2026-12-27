---
type: CommandRun
title: Himalaya Gmail envelope search for 2026-12-21
description: Terminal command listing Gmail emails from Dec 21, 2026
resource: agentmemory://observation/obs_mxzedmav_1d9faa2f29f8
tags: ["Himalaya CLI", "email envelope search", "Gmail", "cron task", "commandrun"]
timestamp: 2026-12-23T00:31:33.415908+00:00
source: agentmemory
session_id: local-22dc93bb94ff175e7d49403539301a37398cdd858beb856ae5b127662cc44316
importance: 4
confidence: 1
---
# Summary

A terminal command searched a Gmail account using the Himalaya CLI email client for all envelopes dated 2026-12-21. The results were filtered to exclude "Re: Hermes Agent" threads and limited to 45 entries, returning a table of email metadata including IDs, subjects, senders, dates, and sizes. This appears to be part of a recurring cron task.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 date 2026-12-21
- Output filtered with grep -v "Re: Hermes Agent" and head -45
- Status: ok, duration 913 ms, no error
- Task ID: cron:4146a8cc1cca:46501b5387fc42b2b8a2f51cc8ab2a4f
- Results include emails from Ground News, WebCatalog, MyMiniFactory, Quora Digest, Starlink, Google AI Studio, Nextdoor, Link, Google Payments

## Concepts
- Himalaya CLI
- email envelope search
- Gmail
- cron task

_Importance: 4 · Confidence: 1_
