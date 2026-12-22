---
type: Error
title: Terminal email extraction returned empty with exit code 1
description: Post-tool-call hook showing failed command on Hermes cache log
resource: agentmemory://observation/obs_mxyh4cso_6c0a3ddc94ae
tags: ["email extraction", "grep regex", "terminal command", "log filtering", "Hermes cache", "error"]
timestamp: 2026-12-22T09:00:33.864117+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 3
confidence: 1
---
# Summary

A terminal command meant to extract unique email addresses from a Hermes cache terminal-output log and filter out known domains returned no results with exit code 1 after 131ms. The empty output with non-zero exit code suggests every address in the log matched an exclusion domain or none were present. This is a non-critical routine command failure captured by the post_tool_call hook.

## Facts
- Command searched /Users/davec/.hermes/cache/terminal-output/out-1797930019-29161-ed70.log for email addresses using grep -oE
- Output was piped through sort -u and grep -viE to exclude approximately 50 domains
- Command completed in 131ms with exit code 1, empty stdout, and no error text
- Task ID: cron:4146a8cc1cca:3b9e2c547c1c453d82ccaaf467b08ced; tool_call_id: call_39ab4060a9e62fa2c14607d3

## Concepts
- email extraction
- grep regex
- terminal command
- log filtering
- Hermes cache

## Files
- `/Users/davec/.hermes/cache/terminal-output/out-1797930019-29161-ed70.log`

_Importance: 3 · Confidence: 1_
