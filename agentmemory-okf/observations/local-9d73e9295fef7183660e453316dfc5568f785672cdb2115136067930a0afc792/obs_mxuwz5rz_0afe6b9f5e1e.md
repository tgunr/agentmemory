---
type: file_write
title: Write AppleScript for Amazon order text extraction
description: Post-tool-call hook output from write_file operation
resource: agentmemory://observation/obs_mxuwz5rz_0afe6b9f5e1e
tags: ["AppleScript", "JavaScript injection", "browser automation", "Amazon order scraping", "file_write"]
timestamp: 2026-12-19T21:13:20.639080+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

An AppleScript was written to /tmp/amz-read-orders.applescript that injects JavaScript into Google Chrome's active tab to scrape order page text from Amazon, targeting specific DOM elements and limiting output to 12000 characters. This supports an Amazon order reading automation workflow.

## Facts
- Wrote /tmp/amz-read-orders.applescript (291 bytes), verified
- AppleScript tells Google Chrome to execute JavaScript in the active tab of the front window
- JS queries #ordersContainer, #a-page, or document.body, normalizes newlines, returns first 12000 characters of innerText
- Operation status: ok, no error, duration 97ms

## Concepts
- AppleScript
- JavaScript injection
- browser automation
- Amazon order scraping

## Files
- `/tmp/amz-read-orders.applescript`

_Importance: 5 · Confidence: 1_
