---
type: Observation
title: Created project-context skill for AGENTS.md repo mapping
description: Skill authored to reduce token waste by documenting repo structure and context files
resource: agentmemory://observation/obs_muwegoru_0804ce955cde
tags: ["AGENTS.md", "repo onboarding", "token efficiency", "skill authoring", "Hermes skills", "context file precedence", "observation"]
timestamp: 2026-10-06T08:11:31.047689+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The agent created a reusable skill that helps authors write project-context files so agents stop rediscovering repository details. The skill includes audit and injection-verification scripts and guidance on file precedence and token discipline. The write succeeded, though two advisory lint findings remain for later patching.

## Facts
- Created skill named project-context in category software-development, version 0.1.0, author Hermes, with tags including Agents-md, Context, Tokens, Onboarding, Repos.
- Skill documents auditing a repo and writing AGENTS.md or equivalent context file; loaded file names are .hermes.md, AGENTS.md, CLAUDE.md, and .cursorrules with first hit winning.
- Specifies AGENTS.md scope as the directory chain from git root to cwd, per-directory precedence AGENTS.override.md then AGENTS.md then agents.md, and a target size of about 2-4 KB.
- Drafts should cover purpose and runtime, a file map with one-line descriptions, exact verify commands, conventions, and token discipline.
- Provides scripts to audit repos and verify injection: scripts/audit_repo.py and scripts/verify_injection.py, run through the terminal tool.
- Skill creation applied 3 operations successfully, with advisory lint warnings that frontmatter lacks a license and that author Hermes should be Hermes Agent or a real contributor name.
- Prerequisites include read_file, search_files, terminal, and write_file; verify_injection.py re-execs into $HERMES_HOME/hermes-agent/.venv/bin/python3, which has ruamel.yaml.

## Concepts
- AGENTS.md
- repo onboarding
- token efficiency
- skill authoring
- Hermes skills
- context file precedence

## Files
- `scripts/audit_repo.py`
- `scripts/verify_injection.py`

_Importance: 5 · Confidence: 1_
