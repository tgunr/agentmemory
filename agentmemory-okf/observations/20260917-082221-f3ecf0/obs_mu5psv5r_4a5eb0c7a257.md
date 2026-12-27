---
type: Error
title: Skill creation rejected: description exceeds 60-character limit
description: legal-evidence-documents skill under legal category failed validation
resource: agentmemory://observation/obs_mu5psv5r_4a5eb0c7a257
tags: ["skill management", "legal evidence documents", "iMessage text export", "description length constraint", "error"]
timestamp: 2026-09-17T15:59:08.221576+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A request to create the legal-evidence-documents skill was rejected because its description exceeded the 60-character limit. The system requires short, trigger-first descriptions for routing, with full procedural detail moved into the skill body. This highlights the constraint that skill metadata must be concise while implementation details live in the content.

## Facts
- Skill "legal-evidence-documents" creation attempted in category "legal"
- Description was 107 characters, exceeding the 60-character system-prompt budget
- System requires descriptions to be one sentence, trigger first, ending with a period
- Long procedural detail must be moved into the skill body, not the description
- Skill content covers iMessage/text export evidence procedures for legal proceedings

## Concepts
- skill management
- legal evidence documents
- iMessage text export
- description length constraint

_Importance: 4 · Confidence: 1_
