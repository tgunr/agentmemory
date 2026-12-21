---
type: CommandRun
title: Checked if agentmemory-okf is a git submodule and reviewed parent repo status
description: SSH to davec@pve.local, repo at /beta/ai/agentmemory
resource: agentmemory://observation/obs_mu708bqp_bc7286e0dde9
tags: ["git submodule", "git status --porcelain", "git ls-files -s", "gitlink mode 160000", "commandrun"]
timestamp: 2026-09-18T13:38:51.887574+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

An SSH command was run to determine whether the agentmemory-okf directory is a git submodule in the parent repository at /beta/ai/agentmemory. The investigation confirmed it is not a submodule—its contents are tracked as regular files with mode 100755—and revealed the parent repo (HEAD=kilo) has 2002 modified tracked files and one untracked backup file, with modifications concentrated in plugin configs, environment files, and GitHub advisory/security files outside the bundle directory.

## Facts
- agentmemory-okf is NOT a git submodule; git ls-files -s shows regular file mode 100755 entries, not gitlink mode 160000
- Parent repo HEAD is kilo; git status --porcelain shows 2002 modified (M) files and 1 untracked (??) file
- Untracked file: src/mcp/standalone.ts.bak
- Modified tracked files outside agentmemory-okf include .claude-plugin/marketplace.json, .codex-plugin/marketplace.json, .env.example, and multiple .github/ files
- Index entries for agentmemory-okf/README.md (blob 6146f31c...) and agentmemory-okf/graph/algorithm-cholesky-decomposition.md (blob f92c8b1a...) confirm regular tracked files

## Concepts
- git submodule
- git status --porcelain
- git ls-files -s
- gitlink mode 160000

## Files
- `/beta/ai/agentmemory`
- `agentmemory-okf/README.md`
- `agentmemory-okf/graph/algorithm-cholesky-decomposition.md`
- `src/mcp/standalone.ts.bak`

_Importance: 5 · Confidence: 1_
