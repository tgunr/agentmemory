---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: terminal command listing recent emails from gmail account
resource: agentmemory://observation/obs_mxypojzs_0cc0d08489e5
tags: ["email CLI", "himalaya", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-22T13:00:13.240403+00:00
source: agentmemory
session_id: local-bd8a8503663b588e98ae1f5c772f397269fc3cd085ba72bb9d34e12c797cf82e
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the most recent 15 email envelopes from the gmail account. The command succeeded with exit code 0 and returned a formatted table of email metadata including subjects, senders, dates, and sizes, useful for monitoring inbox activity.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | tail -40
- Exit code: 0, status: ok, duration: 792ms, no error message
- Returned 15 email envelopes with ID, flags, subject, from, date, and size columns
- Senders include davec@mac.com (Re: Hermes Agent), Quora Digest, Ground News, Starlink, Google AI Studio, Nextdoor, WebCatalog, MyMiniFactory
- Task ID: cron:4146a8cc1cca:e9115b0a500440299299524bc124b566

## Concepts
- email CLI
- himalaya
- Gmail envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
