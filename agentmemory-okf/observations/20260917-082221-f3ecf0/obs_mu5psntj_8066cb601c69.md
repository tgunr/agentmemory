---
type: CommandRun
title: Skill creation failed: missing frontmatter name field
description: skill_manage create legal-evidence-documents returned error
resource: agentmemory://observation/obs_mu5psntj_8066cb601c69
tags: ["skill management", "YAML frontmatter", "legal evidence documents", "imessage-exporter", "commandrun"]
timestamp: 2026-09-17T15:58:58.708622+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted to create a "legal-evidence-documents" skill in the legal category, but the operation failed because the provided YAML frontmatter lacked the required "name" field despite the skill name being passed as a parameter. The skill content details procedures for building court-ready evidence packages from iMessage exports using imessage-exporter, including verbatim transcript parsing, HTML generation, and PDF conversion via Chrome headless.

## Facts
- Action: create, category: legal, skill name: legal-evidence-documents
- YAML frontmatter contained only 'description' field, missing required 'name' field
- Error returned: "Frontmatter must include 'name' field."
- Skill content covers iMessage/text evidence export, parsing, deterioration narratives, HTML/PDF generation for legal proceedings

## Concepts
- skill management
- YAML frontmatter
- legal evidence documents
- imessage-exporter

## Files
- `~/Downloads/<Case>/`

_Importance: 5 · Confidence: 1_
