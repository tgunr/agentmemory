---
type: file_write
title: Create security guide for purging leaked tokens
description: Documentation on remediating credential leaks in Git history
resource: agentmemory://observation/obs_mxowkvkv_5d7b9dad6dd9
tags: ["credential rotation", "git history rewrite", "git filter-repo", "secret scanning", "data redaction", "file_write"]
timestamp: 2026-12-15T16:15:37.183620+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 7
confidence: 1
---
# Summary

A comprehensive technical guide was written to assist in purging leaked credentials from Git repositories. It covers extraction, verification via provider APIs, history rewriting using filter-repo, and sweeping local filesystems for remnants.

## Facts
- Provides a multi-layer strategy: provider validity, history rewrite, local copies, and remote.
- Recommends using `git filter-repo` with `--replace-text` for redaction instead of deleting files.
- Advises against running Git commands on Samba/SMB mounts due to performance/timeout issues.
- Highlights the importance of verifying the scrub with `git cat-file -e` and `git grep`.
- Suggests a specific regex for Hugging Face tokens: `hf_[A-Za-z0-9]{20,}`.

## Concepts
- credential rotation
- git history rewrite
- git filter-repo
- secret scanning
- data redaction

## Files
- `leaked_token_remediation_guide.md`

_Importance: 7 · Confidence: 1_
