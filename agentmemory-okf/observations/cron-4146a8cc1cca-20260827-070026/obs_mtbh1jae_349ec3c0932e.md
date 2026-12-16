---
type: discovery
title: Discovery of email inbox triage skill and himalaya config
description: Searching session history for email triage execution details
resource: agentmemory://observation/obs_mtbh1jae_349ec3c0932e
tags: ["email inbox triage", "himalaya CLI", "headless mail source", "imap search", "cron job", "discovery"]
timestamp: 2026-08-27T12:00:50.910139+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 5
confidence: 1
---
# Summary

Searched session history to understand how the email inbox triage skill operates. Found that it uses the himalaya CLI for headless email access and relies on tracking the last run UTC time to scope inbox searches.

## Facts
- The "email-inbox-triage" skill uses "himalaya" and "google-workspace" as connector skills.
- The skill relies on a headless mail source; GUI clients like Apple Mail are unsuitable for scheduled runs.
- A previous run (cron_4146a8cc1cca_20260826_063013) used an imap_search with a "SINCE" filter based on a `prev_last_run_utc` timestamp.
- `himalaya` is installed and configured at `/Users/davec/.config/himalaya/config.toml`.

## Concepts
- email inbox triage
- himalaya CLI
- headless mail source
- imap search
- cron job

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
