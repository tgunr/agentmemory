---
type: CommandRun
title: Email triage analysis script executed
description: Ran hermes-verify-triage-analyze.py to analyze 1682 emails
resource: agentmemory://observation/obs_mx7g46lb_b5b68ca63d22
tags: ["email triage analysis", "Hermes Agent cron bug", "UnscopedSecretError", "multiplexed profiles", "commandrun"]
timestamp: 2026-12-03T11:02:39.455809+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

Ran the Hermes email triage verification script, which analyzed 1682 messages categorizing deadline subjects, personal-domain known senders, and unread non-noise emails. The output surfaced a Hermes Agent bug (Issue #146428) where cron runs wedge silently due to UnscopedSecretError during home-target resolution with multiplexed profiles.

## Facts
- Command: python3 /tmp/hermes-verify-triage-analyze.py 2&>1 | head -120
- Total messages analyzed: 1682
- DEADLINE subjects: 2 (Open Enrollment deadline approaching)
- PERSONAL-domain/known sender messages: 142 across neesee@mac.com, dirt61dog@yahoo.com, mormor1@juno.com, and others
- UNREAD non-noise messages: 269 from davec@polymicro.net AllMail
- Bug report found in unread mail: Hermes Agent cron wedges on UnscopedSecretError during home-target resolution (Issue #146428)
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15
- Command duration: 1938ms, status: ok, no error

## Concepts
- email triage analysis
- Hermes Agent cron bug
- UnscopedSecretError
- multiplexed profiles

## Files
- `/tmp/hermes-verify-triage-analyze.py`

_Importance: 5 · Confidence: 1_
