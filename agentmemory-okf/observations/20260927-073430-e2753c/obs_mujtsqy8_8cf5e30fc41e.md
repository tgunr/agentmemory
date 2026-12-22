---
type: CommandRun
title: Located compaction execution sites in minified kilo code
description: Python regex scan of /tmp/kilo-strings.txt for compaction near model
resource: agentmemory://observation/obs_mujtsqy8_8cf5e30fc41e
tags: ["compaction", "context compaction", "kilo", "API headers", "stop reason", "commandrun"]
timestamp: 2026-09-27T12:59:47.692402+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A Python script scanned the minified kilo strings file to identify compaction-related execution sites. It found compaction handled as a stop reason, defined in iteration schemas, and invoked via an API request with the x-stainless-helper: compaction header, revealing how context compaction is wired into the codebase.

## Facts
- Script searched /tmp/kilo-strings.txt for occurrences of "compaction" within 150 chars of "model"
- Found compaction contexts at byte offsets 7890924, 7936642, 7944748, 16259216, 16925110
- One site is a switch case mapping stop reason "compaction" to "other"
- Schema defines iterations array with type union including "compaction", "message", "advisor_message", "fallback_message" alongside model and token fields
- API call site sends header "x-stainless-helper: compaction" and throws if response content is not text
- Command exit_code was 0 with no error

## Concepts
- compaction
- context compaction
- kilo
- API headers
- stop reason

## Files
- `/tmp/kilo-strings.txt`

_Importance: 5 · Confidence: 1_
