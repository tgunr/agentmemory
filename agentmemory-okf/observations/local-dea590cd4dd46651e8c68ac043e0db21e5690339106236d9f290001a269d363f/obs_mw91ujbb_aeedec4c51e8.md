---
type: CommandRun
title: Inspect PDF metadata via mdls
description: Attempting to extract text content from VA_Family_Business_Guide_v2.pdf
resource: agentmemory://observation/obs_mw91ujbb_aeedec4c51e8
tags: ["macOS metadata", "mdls", "kMDItemTextContent", "PDF content extraction", "commandrun"]
timestamp: 2026-11-09T09:19:04.771966+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 3
confidence: 0.9
---
# Summary

The agent attempted to retrieve the text content of a PDF file using the macOS metadata tool mdls. The operation returned null, suggesting the metadata index does not contain the text content or the file is not indexed.

## Facts
- Command executed: /usr/bin/mdls -name kMDItemTextContent /Users/davec/Downloads/VA_Family_Business_Guide_v2.pdf
- The output for kMDItemTextContent returned (null)

## Concepts
- macOS metadata
- mdls
- kMDItemTextContent
- PDF content extraction

## Files
- `/Users/davec/Downloads/VA_Family_Business_Guide_v2.pdf`

_Importance: 3 · Confidence: 0.9_
