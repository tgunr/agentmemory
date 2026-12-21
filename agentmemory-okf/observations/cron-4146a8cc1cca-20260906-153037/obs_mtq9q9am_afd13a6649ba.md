---
type: Error
title: execute_code blocked in cron mode while parsing spillover chat logs
description: Cron approval policy rejects arbitrary local Python; fallback to normal tools required
resource: agentmemory://observation/obs_mtq9q9am_afd13a6649ba
tags: ["execute_code blocking", "cron approval policy", "approvals.cron_mode", "spillover cache", "email header extraction", "Python regex parsing", "error"]
timestamp: 2026-09-06T20:32:40.072144+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 4
confidence: 1
---
# Summary

An execute_code call that would have used Python/regex to strip warnings and extract email headers from two spillover cache files was rejected before execution by the cron approval guard, which forbids arbitrary Python when no user is present to approve it. No tool calls were made, so the header extraction still needs to be done with normal file-read/grep style tools, or the profile must explicitly set approvals.cron_mode: approve if it is trusted.

## Facts
- Tool: execute_code; hook: post_tool_call; result status "error", tool_calls_made: 0.
- Error: "BLOCKED: execute_code runs arbitrary local Python (including subprocess calls that bypass shell-string approval checks). Cron jobs run without a user present to approve it. Use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted."
- Intended script read two spillover cache files: ~/.hermes/cache/spillover/chatcmpl-tool-8af74d3187bc0652.txt and ~/.hermes/cache/spillover/chatcmpl-tool-853260fdde5b0188.txt.
- Script used re.search(r'"output": "(.*)', text, re.S) to pull the embedded output payload, then filtered lines starting with "2026-09-06T20:", "Content-Type:", "From:", "Subject:", "Date:", "To:", "Reply-To:", and printed the first 120 matching lines per file followed by "---".
- Purpose appeared to be extracting email-style headers (From/Subject/Date/To/Content-Type) from previously spilled large tool outputs.

## Concepts
- execute_code blocking
- cron approval policy
- approvals.cron_mode
- spillover cache
- email header extraction
- Python regex parsing

## Files
- `~/.hermes/cache/spillover/chatcmpl-tool-8af74d3187bc0652.txt`
- `~/.hermes/cache/spillover/chatcmpl-tool-853260fdde5b0188.txt`

_Importance: 4 · Confidence: 1_
