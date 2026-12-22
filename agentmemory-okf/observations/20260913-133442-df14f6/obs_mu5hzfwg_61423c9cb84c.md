---
type: FileRead
title: texas-landlord-tenant skill viewed
description: skill_view returned the Texas eviction notice and court evidence workflow definition
resource: agentmemory://observation/obs_mu5hzfwg_61423c9cb84c
tags: ["Texas eviction workflow", "Apple Messages extraction from chat.db", "Texas Property Code § 92.0081 and § 92.018", "epoch date correction", "Montgomery County Justice Court filing", "fileread"]
timestamp: 2026-09-17T12:20:18.106368+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

The agent viewed the texas-landlord-tenant skill definition, which defines a workflow for drafting Texas eviction notices, extracting and categorizing Apple Messages as court evidence, and assembling filing packages for Montgomery County Justice Court. It includes Apple epoch date correction rules for chat.db queries, Texas Property Code restrictions on self-help eviction tactics, and document naming and output standards.

## Facts
- Skill name: texas-landlord-tenant; description: Prepare Texas eviction notices and court evidence filings.
- Workflow extracts Apple Messages from /Users/davec/Library/Messages/chat.db with Apple epoch correction: (strftime('%s','<cutoff>') + 978307200) * 1000000000
- All output documents saved as .md in /Users/davec/Downloads/ using naming <document_type>_<tenant_name>.md; never overwrite existing files
- Covers 3-day pay-or-vacate, 30-day termination, barn/storage access restriction, and abandoned property notices
- Cites Texas Property Code § 92.0081 (no lockouts) and § 92.018 (no utility shutoffs); text notice alone is insufficient, door-post with timestamped photo required
- Court filings target Montgomery County Justice Court; evidence packages available in markdown and print-ready HTML

## Concepts
- Texas eviction workflow
- Apple Messages extraction from chat.db
- Texas Property Code § 92.0081 and § 92.018
- epoch date correction
- Montgomery County Justice Court filing

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/`

_Importance: 4 · Confidence: 1_
