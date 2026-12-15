---
type: Error
title: Terminal command failed: himalaya syntax error
description: Attempting to list unread emails via himalaya CLI
resource: agentmemory://observation/obs_mxno4i1g_be4ec4025714
tags: ["CLI argument error", "himalaya CLI", "email automation", "error"]
timestamp: 2026-12-14T19:31:10.036166+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 4
confidence: 1
---
# Summary

A terminal command intended to list unread emails using the himalaya CLI failed because the `--folder` argument is invalid for the `envelope list` subcommand. This prevents the retrieval of unread messages from specific folders like INBOX.

## Facts
- Command attempted: `himalaya envelope list --account default --folder INBOX --unread --limit 100`
- Error: `unexpected argument '--folder' found`
- The `himalaya envelope list` command does not support the `--folder` flag according to the CLI output
- The error occurred for both the 'default' and 'gmail' accounts

## Concepts
- CLI argument error
- himalaya CLI
- email automation

_Importance: 4 · Confidence: 1_
