---
type: CommandRun
title: Himalaya envelope search failed: page-size flag misplaced in query
description: Terminal command to list emails matching subject about a GitHub Personal Access Token found in a commit
resource: agentmemory://observation/obs_mtq6lkbl_da10e1ad9e44
tags: ["Himalaya CLI", "email envelope search query syntax", "CLI argument parsing", "commandrun"]
timestamp: 2026-09-06T19:05:02.229538+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 2
confidence: 1
---
# Summary

A Himalaya CLI command attempted to list email envelopes whose subject matched a message about a GitHub Personal Access Token found in a commit. The --page-size 20 argument was mistakenly placed inside the search query string, causing the query parser to fail. The correct usage is to pass --page-size as a separate top-level flag alongside the search query.

## Facts
- Command used: himalaya envelope list --account default 'subject "GitHub Personal Access Token found in commit" --page-size 20'
- Himalaya parse error: cannot parse search emails query because --page-size 20 was included inside the quoted search string
- Parser reported expected `and`, `or`, or end of input after the quoted subject
- Exit code was 0 despite the error message being printed

## Concepts
- Himalaya CLI
- email envelope search query syntax
- CLI argument parsing

_Importance: 2 · Confidence: 1_
