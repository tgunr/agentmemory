---
type: CommandRun
title: Viewed Claude Design skill documentation
description: Skill view on references/claude-design.md for visual-design skill
resource: agentmemory://observation/obs_mx90leke_a963617e7c79
tags: ["Claude Design skill", "CLI/API mode design", "design system composition", "visual-design", "commandrun"]
timestamp: 2026-12-04T13:23:41.438604+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 3
confidence: 1
---
# Summary

The agent loaded the claude-design skill documentation from references/claude-design.md to understand how to handle design work in a CLI/API environment. The skill defines when to use each of Hermes' three design-related skills and establishes that the default output should be a portable local HTML artifact rather than relying on hosted UI tooling.

## Facts
- Tool skill_view invoked on file references/claude-design.md with skill name visual-design
- Documentation covers three design skills: claude-design (process and taste), popular-web-designs (54 brand design systems), design-md (Google DESIGN.md token spec)
- Runtime mode is CLI/API, not the hosted Claude Design web UI; hosted-only tools like done(), show_html(), fork_verifier_agent() must be ignored
- Default deliverable is a complete local HTML file with self-contained CSS and JavaScript
- Skills compose: popular-web-designs supplies visual vocabulary, claude-design drives brief-to-artifact process, design-md authors persistent token spec files

## Concepts
- Claude Design skill
- CLI/API mode design
- design system composition
- visual-design

## Files
- `references/claude-design.md`

_Importance: 3 · Confidence: 1_
