---
type: Error
title: write_file failed due to incorrect parameter key
description: skill_manage legal-evidence-documents attempted to write references/deterioration-narrative.md
resource: agentmemory://observation/obs_mu5r2pau_bf8cf46e099d
tags: ["write_file API parameter mismatch", "legal evidence documentation", "deterioration narrative template", "error"]
timestamp: 2026-09-17T16:34:46.801201+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

The agent attempted to write a deterioration narrative template to references/deterioration-narrative.md using skill_manage, but the call failed because the input payload used "content" instead of the required "file_content" parameter. The content was a phase-based template for landlord-tenant dispute narratives with rules for verbatim quotes and factual framing.

## Facts
- Tool: skill_manage, action: write_file, skill name: legal-evidence-documents
- Target file: references/deterioration-narrative.md
- Input used key "content" but API requires "file_content" for write_file
- Error message: file_content is required for 'write_file'. Note: this op carries 'content' (that key is for create (and a full-rewrite patch)) — move that text to 'file_content'.
- Result: success=false

## Concepts
- write_file API parameter mismatch
- legal evidence documentation
- deterioration narrative template

## Files
- `references/deterioration-narrative.md`

_Importance: 3 · Confidence: 1_
