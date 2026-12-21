---
type: CommandRun
title: GitHub PAT revoked after exposure in commit
description: Read via himalaya email client from INBOX message 112077
resource: agentmemory://observation/obs_mtpz0huv_cfc299202d7c
tags: ["GitHub Personal Access Token", "credential exposure", "security incident", "token revocation", "IMAP email client", "commandrun"]
timestamp: 2026-09-06T15:32:41.950981+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 8
confidence: 1
---
# Summary

A GitHub security notification email was read via the himalaya terminal client, reporting that a Personal Access Token ("brew") was detected in a commit and automatically revoked. The exposed token appeared in a commit on GitHub repository tgunr/agentmemory referencing a memory markdown file. This is a credential exposure incident requiring token rotation and audit of authorized applications.

## Facts
- Command: himalaya message read --account default --folder INBOX 112077 2&1
- Email from GitHub <support@github.com> to Dave Carlton <davec@polymicro.net> with subject "[GitHub] GitHub Personal Access Token found in commit"
- A GitHub Personal Access Token named "brew" was found in commit 9b5f26061f76541b6533fa13e4aa795983c26a98 and revoked by GitHub
- Exposed token referenced file: agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md in repository tgunr/agentmemory
- IMAP warnings logged: missing UNSEEN OK untagged response and rectified missing text field
- Exit code 0; no local file modifications occurred

## Concepts
- GitHub Personal Access Token
- credential exposure
- security incident
- token revocation
- IMAP email client

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 8 · Confidence: 1_
