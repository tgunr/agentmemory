---
type: CommandRun
title: Git log shows recent email authentication commits
description: In hermes-agent repository at /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mun0la94_0175b940bf5f
tags: ["git", "email authentication", "SPF", "DKIM", "DMARC", "Authentication-Results", "commandrun"]
timestamp: 2026-09-29T18:33:15.299781+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A git status/diff/log command was run in the hermes-agent repository. The working tree is clean, and the three most recent commits all focus on email authentication improvements: SPF/DKIM/DMARC parsing, Authentication-Results header handling, and From length capping.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command exit code: 0
- Git working tree is clean (no status or diff output)
- Commit 6f7a7991bb: test(email): pin both spf clause orders and name the auth-results test for what it covers
- Commit 3f4533b9de: fix(email): read spf/dkim verdicts from their own Authentication-Results clause
- Commit 517a97cd31: fix(email): cap From length, quote/comment-aware dmarc clauses, keep commented names

## Concepts
- git
- email authentication
- SPF
- DKIM
- DMARC
- Authentication-Results

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
