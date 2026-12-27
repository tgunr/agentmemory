---
type: file_write
title: Write check2.js to inspect index.html for root-absolute api/token refs
description: Node script validates inline script and counts remaining root-absolute references
resource: agentmemory://observation/obs_mtr5j8yg_23cf20f7e1a4
tags: ["Node.js", "regex extraction", "lint validation", "file_write"]
timestamp: 2026-09-07T11:23:00.755502+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

A small Node.js check script was written to validate the bundled index.html inline script and report any remaining root-absolute /api/ or /token references. It executes the extracted script content via new Function and prints the count of matching references.

## Facts
- Created /tmp/apple-all-deploy/check2.js (resolved to /private/tmp/apple-all-deploy/check2.js)
- Script reads index.html, extracts first script tag content, validates it with new Function, and counts root-absolute /api/ or /token references
- 310 bytes written, directories created, file verified, lint status ok

## Concepts
- Node.js
- regex extraction
- lint validation

## Files
- `/tmp/apple-all-deploy/check2.js`

_Importance: 3 · Confidence: 1_
