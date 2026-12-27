---
type: Error
title: Failed write_file due to incorrect parameter name
description: skill_manage tool rejected 'content' key, requires 'file_content'
resource: agentmemory://observation/obs_mu5pw1gg_7ae49cc48569
tags: ["skill_manage", "write_file parameter error", "file_content vs content", "legal document template", "HTML template", "error"]
timestamp: 2026-09-17T16:01:36.349157+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

The agent attempted to write a print-ready HTML template file using skill_manage with action write_file, but the call failed because the parameter was named 'content' instead of 'file_content'. The tool explicitly requires 'file_content' for write operations, while 'content' is reserved for create/full-rewrite patches. The file was intended to serve as a reference template for generating court-ready HTML from consolidated transcript and evidence markdown.

## Facts
- Tool: skill_manage, action: write_file, skill name: legal-evidence-documents
- Target file path: references/print-ready-html.md
- Error message: file_content is required for 'write_file'. Note: this op carries 'content' (that key is for create (and a full-rewrite patch)) — move that text to 'file_content'.
- Success: false
- Intended content: print-ready HTML template for court documents covering 366 messages from March 14 – September 17, 2026, Montgomery County JP Precinct 1

## Concepts
- skill_manage
- write_file parameter error
- file_content vs content
- legal document template
- HTML template

## Files
- `references/print-ready-html.md`

_Importance: 4 · Confidence: 1_
