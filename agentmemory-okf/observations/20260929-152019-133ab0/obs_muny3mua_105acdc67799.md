---
type: FileRead
title: Viewed github-workflows skill document
description: Complete GitHub workflow reference skill loaded successfully
resource: agentmemory://observation/obs_muny3mua_105acdc67799
tags: ["GitHub workflows", "gh CLI", "PR lifecycle", "code review", "repository management", "fileread"]
timestamp: 2026-09-30T10:11:18.752187+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

The github-workflows skill document was loaded, providing a complete reference for GitHub operations across authentication, repository management, PR lifecycle, code review, and issues. It includes a quick decision guide mapping tasks to reference files and highlights two important gotchas about account identity mismatch and existing-repo wiring.

## Facts
- Skill "github-workflows" v1.0.0 by Hermes Agent, MIT license
- Covers auth setup, repo management, PR lifecycle, code review, issues; gh CLI and curl fallbacks
- Tags: GitHub, PR, Issues, Review, Auth, Repos, CI/CD
- Five reference sections: github-auth.md, github-repo-management.md, github-pr-workflow.md, github-code-review.md, github-issues.md
- Gotcha: gh account (gh api user) differs from local git identity (git config user.email); verify ownership with gh repo view
- Gotcha: wiring an existing repo as private upstream requires creating empty remote then manual git remote add + push; avoid gh repo create --source . for initialized repos
- Shared setup pattern detects gh CLI auth status and sets AUTH variable to "gh" or falls back to curl

## Concepts
- GitHub workflows
- gh CLI
- PR lifecycle
- code review
- repository management

## Files
- `references/github-auth.md`
- `references/github-repo-management.md`
- `references/github-pr-workflow.md`
- `references/github-code-review.md`
- `references/github-issues.md`

_Importance: 3 · Confidence: 1_
