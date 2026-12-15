---
type: CommandRun
title: List Himalaya email envelopes
description: Querying recent emails using himalaya CLI
resource: agentmemory://observation/obs_mttnup6y_dc477ea119dd
tags: ["IMAP protocol", "email envelope", "CLI email client", "GitHub Actions failure", "commandrun"]
timestamp: 2026-09-09T05:31:20.452999+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_003034
importance: 3
confidence: 1
---
# Summary

The user queried the Himalaya email client to list recent envelopes. This revealed several recent messages, including a notable failure notification for a GitHub action in the hermes-agent repository.

## Facts
- Command executed: himalaya envelope list --account default
- Retrieved emails from 2026-09-01 onwards
- Identified email ID 112125 regarding a GitHub workflow failure: [tgunr/hermes-agent] Run failed: .github/workflows/install-e2e.yml
- Observed IMAP protocol warnings regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- email envelope
- CLI email client
- GitHub Actions failure

_Importance: 3 · Confidence: 1_
