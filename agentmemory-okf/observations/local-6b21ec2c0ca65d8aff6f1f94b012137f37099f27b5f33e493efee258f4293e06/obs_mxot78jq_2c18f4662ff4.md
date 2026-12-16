---
type: Error
title: Himalaya envelope search command failed
description: Terminal command for email search returned exit code 1
resource: agentmemory://observation/obs_mxot78jq_2c18f4662ff4
tags: ["CLI syntax error", "email search query", "himalaya CLI", "error"]
timestamp: 2026-12-15T14:41:01.958751+00:00
source: agentmemory
session_id: local-6b21ec2c0ca65d8aff6f1f94b012137f37099f27b5f33e493efee258f4293e06
importance: 3
confidence: 1
---
# Summary

An attempt to search for unread emails after a specific date using the Himalaya CLI failed due to a syntax error in the query string. The parser rejected the query format, suggesting a mismatch between the provided command and the expected syntax for the 'envelope search' tool.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --query 'unread after:2026-12-13'
- Error: Parser could not handle the query string
- Parser error details: found '-' expected 'not', 'date', 'after', 'from', 'to', 'subject', 'body', 'flag', or (nested filter)

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
