---
type: CommandRun
title: Himalaya envelope list help + broader mail listing since 2026-08-20
description: Explored himalaya query syntax and listed recent envelopes for the default account
resource: agentmemory://observation/obs_mteqx686_f34d47bb3d7d
tags: ["himalaya CLI", "email envelope filtering", "query syntax (not/and/or operators)", "Netdata alerting", "GitHub Actions workflow failure", "commandrun"]
timestamp: 2026-08-29T19:00:42.049797+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_140002
importance: 3
confidence: 1
---
# Summary

The agent inspected the himalaya CLI's envelope list help to learn its filter/sort query grammar, then ran a broad listing for the default account covering everything after 2026-08-20. The listing succeeded with 10 recent messages, revealing two Netdata UPS warning alerts on host pve, a failed GitHub Actions E2E run for tgunr/hermes-agent, and a model-availability notice from Ollama. This establishes the query syntax and gives a baseline of recent inbox activity for subsequent mail triage.

## Facts
- Command: cd ~ && himalaya envelope list --help; then himalaya envelope list --account default after 2026-08-20
- himalaya envelope list supports filter queries with 3 operators (not, and, or) and 8 conditions: date, before, after, from, to, subject, body, flag
- Sort queries start with "order by" and support 4 kinds (e.g. date) and 2 orders
- Listing returned 10 envelopes, IDs 111917-111926, all dated 2026-08-28/2026-08-29, exit code 0
- Notable mail: Netdata Cloud "Raised to Warning, APC UPS last collection = 00:00:07 ago, on pve" and "APC UPS communication link is lost = 1 status, on pve" (both 2026-08-28 20:55 UTC)
- Also present: GitHub Actions failure "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)" from Dave Carlton, and Ollama "GLM 5.3 & 5.3 Flash models are now available"
- Envelope table columns: ID, FLAGS, SUBJECT, FROM, DATE; all listed envelopes had empty FLAGS

## Concepts
- himalaya CLI
- email envelope filtering
- query syntax (not/and/or operators)
- Netdata alerting
- GitHub Actions workflow failure

_Importance: 3 · Confidence: 1_
