---
type: CommandRun
title: List Himalaya Envelopes
description: Executing himalaya envelope list to view recent email messages
resource: agentmemory://observation/obs_mttih3pl_3ece7d5f63c6
tags: ["IMAP protocol", "CLI envelope management", "GitHub Actions failure", "himalaya CLI", "commandrun"]
timestamp: 2026-09-09T03:00:48.003268+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_220010
importance: 2
confidence: 1
---
# Summary

The user listed the most recent envelopes using the himalaya CLI. The output reveals several recent emails, including one notification about a failed GitHub action in the hermes-agent repository, alongside some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -s 5
- Shows 5 recent envelopes with IDs 112128 down to 112124
- IMAP client warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- One envelope (112125) concerns a failed GitHub workflow: [tgunr/hermes-agent]

## Concepts
- IMAP protocol
- CLI envelope management
- GitHub Actions failure
- himalaya CLI

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 2 · Confidence: 1_
