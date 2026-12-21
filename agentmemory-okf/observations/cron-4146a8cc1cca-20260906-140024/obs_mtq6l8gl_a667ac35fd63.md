---
type: CommandRun
title: GitHub PAT revoked after token found in commit
description: Himalaya message 112077 contained GitHub security notice about a revoked personal access token.
resource: agentmemory://observation/obs_mtq6l8gl_a667ac35fd63
tags: ["GitHub Personal Access Token", "secret scanning", "Himalaya CLI", "IMAP email retrieval", "agentmemory repository", "commandrun"]
timestamp: 2026-09-06T19:04:46.860886+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 8
confidence: 1
---
# Summary

The command read email message 112077 from the default Himalaya account and returned a GitHub security notice. The notice says a personal access token was found in an agentmemory commit and has been revoked, so affected app access to GitHub must be restored with a new token. The IMAP warnings suggest the mail fetch response was partially malformed or incomplete.

## Facts
- Command: himalaya message read --account default 112077; exit code 0.
- Email from GitHub support@github.com to Dave Carlton davec@polymicro.net with subject [GitHub] GitHub Personal Access Token found in commit.
- GitHub reported a valid GitHub Personal Access Token in commit content at https://github.com/tgunr/agentmemory/blob/9b5f26061f76541b6533fa13e4aa795983c26a98/agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md and revoked it.
- Apps using the revoked token cannot authenticate to GitHub; GitHub advised reviewing authorized applications, reviewing the security log, and generating a new token.
- IMAP client warnings included rectified missing text, HIGHESTMODSEQ 15407848, and a missing required UNSEEN OK untagged response while reading the message.

## Concepts
- GitHub Personal Access Token
- secret scanning
- Himalaya CLI
- IMAP email retrieval
- agentmemory repository

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 8 · Confidence: 1_
