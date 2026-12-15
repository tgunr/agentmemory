---
type: CommandRun
title: List email envelopes via Himalaya
description: Using terminal to query mail account
resource: agentmemory://observation/obs_mxoi4g5p_b540ff2fe955
tags: ["himalaya cli", "email envelope", "imap", "commandrun"]
timestamp: 2026-12-15T09:30:56.077605+00:00
source: agentmemory
session_id: local-19f276f14c7daf28f9aaa6ed833c2e8e391aef98c6469c733d6f749d059ad13f
importance: 3
confidence: 1
---
# Summary

The user ran a command using the Himalaya CLI to list the most recent email envelopes in JSON format. This allows for inspection of recent incoming mail, subjects, and metadata.

## Facts
- Command executed: himalaya envelope list --account default --page-size 25 --json
- Retrieved a list of email envelopes including IDs, message-ids, subjects, and senders
- Sample subjects include "HARVEY HOLIDAY DEALS!", "Your latest updates from Weaver's Space!", and "Auctions of Interest"
- The user account involved is 'default'

## Concepts
- himalaya cli
- email envelope
- imap

## Files
- `/tmp/herr.txt`

_Importance: 3 · Confidence: 1_
