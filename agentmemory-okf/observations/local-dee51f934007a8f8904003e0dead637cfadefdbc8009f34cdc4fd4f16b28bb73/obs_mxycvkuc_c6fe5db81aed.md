---
type: CommandRun
title: Himalaya email search command failed
description: Attempted to search emails by subject for Sanoid/Syncoid monitoring alerts
resource: agentmemory://observation/obs_mxycvkuc_c6fe5db81aed
tags: ["Himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-12-22T07:01:45.924688+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 3
confidence: 1
---
# Summary

The attempted Himalaya email search failed because the provided subject and pagination flags were not accepted as a valid query. The CLI requires a different filter syntax, so no email results were retrieved.

## Facts
- Command run: himalaya envelope search --account default --subject "Sanoid/Syncoid Monitoring: Critical Issues" --page-size 15
- Himalaya returned a query parse error and did not execute the search
- The error indicates the CLI interpreted the flags as part of the search query and expected filter syntax such as subject, date, from, to, or body
- Tool exit_code was 0 despite the application-level error message

## Concepts
- Himalaya CLI
- email search query syntax

_Importance: 3 · Confidence: 1_
