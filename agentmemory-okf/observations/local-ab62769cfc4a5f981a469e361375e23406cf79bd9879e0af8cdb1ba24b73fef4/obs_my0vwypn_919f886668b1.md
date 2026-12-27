---
type: Error
title: Himalaya envelope list query syntax error
description: Attempted to list Gmail envelopes after a date
resource: agentmemory://observation/obs_my0vwypn_919f886668b1
tags: ["himalaya CLI", "email envelope listing", "error"]
timestamp: 2026-12-24T01:30:15.611396+00:00
source: agentmemory
session_id: local-ab62769cfc4a5f981a469e361375e23406cf79bd9879e0af8cdb1ba24b73fef4
importance: 3
confidence: 1
---
# Summary

The terminal command failed because himalaya envelope list does not accept a bare positional query string like "after 2026-12-22". The filtering must use a supported option or query syntax instead.

## Facts
- Command: himalaya envelope list --account gmail --page-size 60 "after 2026-12-22"
- Error: unexpected argument 'after 2026-12-22'
- The positional query argument is not accepted by this himalaya version

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
