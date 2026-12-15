---
type: CommandRun
title: Terminal command timeout
description: himalaya envelope list command exceeded 25s limit
resource: agentmemory://observation/obs_mxoe4lz6_40fe7f528891
tags: ["command timeout", "himalaya CLI", "Gmail API", "commandrun"]
timestamp: 2026-12-15T07:39:05.154461+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 3
confidence: 1
---
# Summary

The attempt to list Gmail envelopes using the himalaya CLI timed out after 25 seconds. This prevented the retrieval of the JSON envelope data, likely due to network latency or a large number of messages.

## Facts
- Command: echo recovered; himalaya envelope list --account gmail -s 5 --json 2>/tmp/hermes-gmail-err.txt | head -c 2000; echo; echo done_gmail
- Exit code 124 indicates a timeout occurred
- The timeout threshold was set to 25 seconds
- Error logs redirected to /tmp/hermes-gmail-err.txt

## Concepts
- command timeout
- himalaya CLI
- Gmail API

## Files
- `/tmp/hermes-gmail-err.txt`

_Importance: 3 · Confidence: 1_
