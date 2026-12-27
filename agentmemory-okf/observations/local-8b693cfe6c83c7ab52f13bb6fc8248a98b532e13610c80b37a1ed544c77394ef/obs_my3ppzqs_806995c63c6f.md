---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran terminal command to list recent Gmail email headers
resource: agentmemory://observation/obs_my3ppzqs_806995c63c6f
tags: ["himalaya email CLI", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-26T01:00:11.188508+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 3
confidence: 1
---
# Summary

A terminal command executed successfully to list the 10 most recent Gmail envelope headers using the himalaya CLI. The output includes emails from davec@mac.com about "Re: Hermes Agent", Apple password reset emails, and a Facebook login alert. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 10 2&>1 | head -40
- Exit code: 0, duration: 1108 ms, status: ok
- Account: gmail
- Task ID: cron:4146a8cc1cca:cfb80f196347467ab3914b330d38c2a9
- Output table lists 10 emails including subjects from davec@mac.com, Apple, and Facebook

## Concepts
- himalaya email CLI
- Gmail envelope listing

_Importance: 3 · Confidence: 1_
