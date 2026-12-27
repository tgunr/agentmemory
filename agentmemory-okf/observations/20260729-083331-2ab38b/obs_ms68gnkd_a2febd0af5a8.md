---
type: CommandRun
title: Git log of main-upstream-merged (15 commits)
description: Recent history on hermes-agent main-upstream-merged branch
resource: agentmemory://observation/obs_ms68gnkd_a2febd0af5a8
tags: ["git history", "hermes-agent", "desktop features", "gateway fixes", "commandrun"]
timestamp: 2026-07-29T15:22:06.539367+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

Ran git log on the main-upstream-merged branch to review recent history. The 15 most recent commits span desktop features, TUI cost display, CLI routing, gateway profile/BlueBubbles fixes, cron credential tests, model cache hardening, and a refactor folding simplify-code review findings.

## Facts
- Branch: main-upstream-merged in ~/.hermes/hermes-agent
- Latest commit 39d232245: feat(desktop): cross-profile pulse indicators on profile rail
- 2d504399b: feat(desktop): /project slash command + /model picker reveal
- cf040724a: feat(tui): show per-session cost in status bar
- 7366e69ae: fix(gateway): scope terminal config bridge to requested profile in _resolve_chat_argv
- c5d109179: feat(cli): /route slash command for prompt-time routing recommendation
- ca9b29545: fix(gateway): report profile derived from HERMES_HOME, not sticky active_profile
- a328af817: fix(gateway): break BlueBubbles self-answering echo loop on Tahoe
- 41a07f5b8: test(cron): lock the #65773 env-injected credential contract at the cron layer
- 5cc5c58e0: fix(gateway): flush pending memory writes before session teardown (#73297)
- 222ea2b6c: refactor: fold simplify-code review findings
- ccf7129ed: fix: restore zero-arg fetch_models_dev call on default paths
- 11ca7eedf: fix: follow-up hardening for salvaged #73621 + #35853
- a479a1599: fix(models): use stale cache before models.dev refresh
- 8c50aaceb: fix(gateway): keep models.dev refreshes off event loop
- 9d6b9f44f: chore: map megusta52@proton.me -> DonutsDelivery for attribution audit

## Concepts
- git history
- hermes-agent
- desktop features
- gateway fixes

## Files
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
