---
type: FileRead
title: Read secret-hygiene reference
description: Reviewing procedures for purging leaked tokens from git history
resource: agentmemory://observation/obs_mxowkycs_19e9aeb0c240
tags: ["git history rewriting", "secret remediation", "git filter-repo", "credential rotation", "token purging", "fileread"]
timestamp: 2026-12-15T16:15:40.780511+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The agent read a reference document detailing the technical process for remediating leaked credentials within a Git repository. This includes specific CLI commands for token extraction, validation, and history rewriting to ensure complete removal from all commits.

## Facts
- Leaked tokens must be handled in four layers: provider validity, history rewrite, local copies, and remote.
- Recommended tool for history rewriting is `git filter-repo` using the `--replace-text` flag.
- Workflow involves extracting tokens to a file, checking live status via provider API (e.g., Hugging Face `whoami-v2`), and performing the scrub on a local copy rather than a network mount.
- Verification steps include checking for unreachable old SHAs and ensuring `git grep` returns no matches for the leaked tokens.

## Concepts
- git history rewriting
- secret remediation
- git filter-repo
- credential rotation
- token purging

## Files
- `references/leaked-token-git-history.md`

_Importance: 5 · Confidence: 1_
