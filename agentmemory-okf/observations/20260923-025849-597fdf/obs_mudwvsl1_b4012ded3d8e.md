---
type: task
title: Created skill person-lookup-public-records
description: skill_manage create operation in research category
resource: agentmemory://observation/obs_mudwvsl1_b4012ded3d8e
tags: ["skill management", "public records research", "person lookup and identity verification", "Tyler Odyssey portal scraping", "task"]
timestamp: 2026-09-23T09:39:31.568998+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The agent created a research skill for verifying a person's DOB, identity, and criminal history using public records only. The creation succeeded but emitted advisory lint warnings about missing frontmatter metadata and a missing "## When to Use" section; these are non-blockers and can be fixed with a patch operation.

## Facts
- Skill "person-lookup-public-records" created via skill_manage(action="create", category="research")
- Write succeeded; operations_applied: 1; file_path: null
- Lint warnings: missing frontmatter version, author, license, metadata.hermes.tags, metadata.hermes.related_skills
- Missing-section warning: no "## When to Use" section found
- Lint hint: patch with skill_manage(action="patch") to match Hermes skill standards
- Skill content restricts lookups to public records only; no paid account, CAPTCHA defeat, or login-wall bypass
- Source ladder includes county court portals, Texas OCA, TDCJ, Federal BOP, VineLink, and TX DPS Conviction Database as paid fallback

## Concepts
- skill management
- public records research
- person lookup and identity verification
- Tyler Odyssey portal scraping

_Importance: 4 · Confidence: 1_
