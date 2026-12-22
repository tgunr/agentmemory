---
type: CommandRun
title: himalaya inbox search failed: flags passed inside query string
description: Attempting to search Gmail INBOX for unseen mail via himalaya envelope search
resource: agentmemory://observation/obs_mxxdgvc2_ce65f2794bad
tags: ["himalaya CLI", "envelope search query parsing", "Gmail account email search", "CLI flag placement", "commandrun"]
timestamp: 2026-12-21T14:30:33.122928+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

The agent tried to find unflagged/unseen mail in the Gmail INBOX with himalaya, but placed the size/wait flags (`-s 40 -w 200`) inside the query string, so the query parser treated them as filter tokens and rejected the expression. The fix is to move those flags before the query or remove them so the search can execute.

## Facts
- Command run: cd /tmp && /opt/homebrew/bin/himalaya envelope search --account gmail -m INBOX "not flag seen" -s 40 -w 200 2>&1 | head -50
- Himalaya returned: cannot parse search emails query `not flag seen -s 40 -w 200`
- Parser error pointed at `-s`: expected space between filters, `and`, `or`, or end of input
- Exit code 0 and status ok, but stderr contains the parse error; tool suggested --log-level for verbose logs

## Concepts
- himalaya CLI
- envelope search query parsing
- Gmail account email search
- CLI flag placement

_Importance: 2 · Confidence: 1_
