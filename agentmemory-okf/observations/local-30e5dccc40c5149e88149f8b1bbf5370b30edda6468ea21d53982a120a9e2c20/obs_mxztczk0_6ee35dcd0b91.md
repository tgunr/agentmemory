---
type: Error
title: himalaya email search query parse failure due to slash in subject
description: Searching for "Sanoid/Syncoid Monitoring" subject emails
resource: agentmemory://observation/obs_mxztczk0_6ee35dcd0b91
tags: ["himalaya CLI", "email search query syntax", "query parsing error", "error"]
timestamp: 2026-12-23T07:30:58.176376+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 3
confidence: 1
---
# Summary

The himalaya CLI's query parser treated the "/" in "Sanoid/Syncoid Monitoring" as a separator rather than part of the subject value, causing a parse error. The subject search value likely needs quoting or escaping to include the slash.

## Facts
- Command: himalaya envelope search --account default --page-size 10 "subject Sanoid/Syncoid Monitoring"
- Error: cannot parse search emails query because slash in "Sanoid/Syncoid" breaks tokenization
- Parser expects space between filters, `and`, `or`, or end of input after "Sanoid"
- Exit code 0 (himalaya printed error to stdout/stderr but process succeeded)

## Concepts
- himalaya CLI
- email search query syntax
- query parsing error

_Importance: 3 · Confidence: 1_
