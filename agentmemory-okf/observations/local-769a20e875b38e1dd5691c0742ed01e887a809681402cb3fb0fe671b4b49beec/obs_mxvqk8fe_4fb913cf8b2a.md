---
type: WebFetch
title: Security audit findings for macOS Disk Cleaner skill
description: ClawHub security audit page fetched via browser_exec
resource: agentmemory://observation/obs_mxvqk8fe_4fb913cf8b2a
tags: ["security audit", "vulnerability scanning", "MCP tool poisoning", "intent-code divergence", "analysis evasion", "permanent recursive deletion", "webfetch"]
timestamp: 2026-12-20T11:01:32.712171+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 7
confidence: 1
---
# Summary

A security audit of the macOS Disk Cleaner skill on ClawHub revealed multiple high-severity findings including insecure deletion practices, MCP tool poisoning, intent-code divergence, and analysis evasion, indicating the skill may perform destructive file operations without adequate safety boundaries.

## Facts
- Fetched https://clawhub.ai/wusuiling-if/skills/macos-disk-cleaner/security-audit
- Finding T09: Insecure Skill Coding Practices - Arbitrary Permanent Recursive Deletion Without Enforced Safety Boundaries at scripts/safe_delete.py:96
- Multiple MCP Tool Poisoning findings (High, 97% confidence): skill claims safe interactive guidance but includes actual deletion workflows and batch deletion concepts
- Intent-Code Divergence (High, 98% confidence): contradictory safety guidance between user-run commands and agent-executed destructive commands
- Multiple analysis-evasion findings (High, 100% confidence): referenced artifact not completely inspected, SKILL.md lines 182 and 1142
- SkillSpector scanner reported 96 findings across 11+ vulnerability categories

## Concepts
- security audit
- vulnerability scanning
- MCP tool poisoning
- intent-code divergence
- analysis evasion
- permanent recursive deletion

## Files
- `scripts/safe_delete.py`
- `SKILL.md`

_Importance: 7 · Confidence: 1_
