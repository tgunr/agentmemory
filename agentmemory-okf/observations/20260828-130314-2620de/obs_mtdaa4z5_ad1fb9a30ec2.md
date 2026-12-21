---
type: FileRead
title: Read SKILL.md documentation for projects-use-workflow
description: Lines 130-164 of 184 from /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
resource: agentmemory://observation/obs_mtdaa4z5_ad1fb9a30ec2
tags: ["documentation", "workflow verification", "environment variable persistence", "idempotent code propagation", "symlink handling", "security-protected config", "fileread"]
timestamp: 2026-08-28T18:27:07.308977+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

Read documentation describing the multi-profile editing and verification workflow for the projects-use-workflow skill. The document outlines a 4-step process for propagating changes across 10 profile copies with an idempotent propagator, plus warnings about HERMES_PROJECT_FILE persistence, dangling symlinks, and config.yaml write protection. A verification checklist ensures CD: marker output and --no-cd behavior are correct across all copies.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Read offset 130, limit 35; total lines 184, file size 8889 bytes, truncated
- Edit workflow: edit canonical cc copy, verify locally with python3 scripts/verify_projects.py (must stay 126/126), apply additive patch to other 9 copies
- Idempotent propagator checks if "def cmd_use" in src: skip before applying patches
- HERMES_PROJECT_FILE env var persists in shell and can cause real runs to hit temp registry files; always unset before touching real registry
- Dangling symlinks in profile skills/productivity/projects can point to nonexistent global skill; fix by rm -f and creating real dir copy
- config.yaml is security-protected; agent is BLOCKED from writing it; use hermes config set quick_commands.pu.command '...' instead
- Verification checklist: grep for '^CD:' marker (expect 1), --no-cd suppresses it (expect 0), all 10 copies must have "--no-cd" and print(f"CD: {path}")
- verify_projects.py auto-discovers and tests every profile copy, reports per-profile pass/fail, catches stale/missing copies

## Concepts
- documentation
- workflow verification
- environment variable persistence
- idempotent code propagation
- symlink handling
- security-protected config

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 4 · Confidence: 1_
