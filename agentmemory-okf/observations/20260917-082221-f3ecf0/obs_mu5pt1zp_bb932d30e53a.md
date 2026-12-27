---
type: subagent
title: Skill 'legal-evidence-documents' created in legal category
description: Post-tool-call result from skill_manage(action='create')
resource: agentmemory://observation/obs_mu5pt1zp_bb932d30e53a
tags: ["skill management", "legal evidence documentation", "iMessage export parsing", "frontmatter metadata", "subagent"]
timestamp: 2026-09-17T15:59:17.074550+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A new legal skill was created to build court-ready evidence packages from iMessage/text exports. The skill defines procedures for exporting, parsing, appending real-time messages, building deterioration narratives, generating print-ready HTML, and converting to PDF. It was created successfully but carries four advisory lint warnings about missing frontmatter metadata fields required by Hermes skill standards.

## Facts
- Skill name: legal-evidence-documents; category: legal
- Skill path: legal/legal-evidence-documents; SKILL.md at /Users/davec/.hermes/skills/legal/legal-evidence-documents/SKILL.md
- Four lint warnings: missing frontmatter 'version', 'author', 'license', and metadata.herme.tags/related_skills
- Lint warnings are advisory, not blockers; fixable via skill_manage(action='patch')
- Skill covers iMessage export parsing, chronological transcripts, deterioration narratives, HTML/PDF generation, and Texas Prop. Code §92.008/§92.0081 citation protocol

## Concepts
- skill management
- legal evidence documentation
- iMessage export parsing
- frontmatter metadata

## Files
- `/Users/davec/.hermes/skills/legal/legal-evidence-documents/SKILL.md`

_Importance: 5 · Confidence: 1_
