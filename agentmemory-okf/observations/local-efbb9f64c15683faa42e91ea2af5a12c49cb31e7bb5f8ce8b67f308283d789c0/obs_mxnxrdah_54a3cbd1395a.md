---
type: CommandRun
title: Explore himalaya envelope command usage and list mailboxes
description: Running help and listing INBOX contents for default and gmail accounts
resource: agentmemory://observation/obs_mxnxrdah_54a3cbd1395a
tags: ["CLI tool usage", "email envelope search", "himalaya envelope DSL", "multi-account email management", "commandrun"]
timestamp: 2026-12-15T00:00:53.513180+00:00
source: agentmemory
session_id: local-efbb9f64c15683faa42e91ea2af5a12c49cb31e7bb5f8ce8b67f308283d789c0
importance: 3
confidence: 1
---
# Summary

The agent explored the `himalaya` CLI tool to understand how to search and list email envelopes. It retrieved the help documentation for searching and attempted to list the first 30 envelopes from the INBOX of both the 'default' and 'gmail' accounts.

## Facts
- The `himalaya envelope search` command supports a shared DSL for filtering by date, from, to, subject, body, and flags.
- Commands executed: `himalaya envelope search --help`, `himalaya envelope list --account default --mailbox INBOX --json`, and `himalaya envelope list --account gmail --mailbox INBOX --json`.
- The `himalaya` tool supports multiple backends including imap, jmap, gmail, msgraph, and maildir.

## Concepts
- CLI tool usage
- email envelope search
- himalaya envelope DSL
- multi-account email management

## Files
- `/tmp/default.json`
- `/tmp/gmail.json`
- `/tmp/e1.txt`
- `/tmp/e2.txt`

_Importance: 3 · Confidence: 1_
