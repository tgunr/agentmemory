---
type: discovery
title: Viewed github-issue-to-pr skill definition
description: End-to-end skill for carrying a GitHub issue to a verified PR
resource: agentmemory://observation/obs_muny3l7e_5652e2724ba8
tags: ["GitHub issue to PR workflow", "Premise validation", "Regression test sabotage", "Honest CI reporting", "discovery"]
timestamp: 2026-09-30T10:11:16.631676+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

The skill_view call loaded the github-issue-to-pr skill, which prescribes an end-to-end discipline for turning a GitHub issue into a verified PR. It emphasizes premise validation, duplicate sweeps, class-level fixes, and honest CI reporting, with sibling skills handling their own mechanics.

## Facts
- Skill "github-issue-to-pr" v0.1.0 by Ben Barclay (Hermes Agent), MIT, platforms linux/macos/windows
- Purpose: carry a GitHub issue to a tested, verified PR with honest CI state
- Related skills: github-issues, github-pr-workflow, systematic-debugging, test-driven-development, requesting-code-review
- Procedure: read live issue body+thread; sweep for existing/duplicate PRs and recent commits; validate premise against current code and design intent; define acceptance and risk; implement smallest complete change and fix the class; prove regression test bites (sabotage)
- Not for: reviewing an existing PR or answering code questions with no requested change

## Concepts
- GitHub issue to PR workflow
- Premise validation
- Regression test sabotage
- Honest CI reporting

_Importance: 4 · Confidence: 1_
