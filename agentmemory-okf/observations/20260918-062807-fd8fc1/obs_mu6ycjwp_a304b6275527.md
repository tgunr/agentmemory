---
type: CommandRun
title: Checked main ancestry and log ranges in hermes-agent
description: Git branch comparison in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mu6ycjwp_a304b6275527
tags: ["Git branch divergence", "git merge-base ancestry check", "git log commit ranges", "tui_gateway lease management", "computer-use eviction policy", "commandrun"]
timestamp: 2026-09-18T12:46:09.862362+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

A git ancestry check showed main is not an ancestor of local, confirming the branches are diverged. The log ranges reveal recent TUI gateway lease/takeover work on main and local-side merges plus sidebar profile switching on local. This matters before any branch integration or merge decision.

## Facts
- Ran git commands in ~/.hermes/hermes-agent via execute_code terminal with a 60s timeout; completed in 13.62s.
- git merge-base --is-ancestor main local returned false, so main is NOT contained in local.
- The local..main range shows commits reachable from main but not local, headed by 251e5f7c0a refactor(tui_gateway): one lease-metadata constructor, takeover selector/effector split, mark clears on re-own.
- Next local..main commits: 8039bb1e61 fix(tui_gateway): lease takeover stays within the profile and spares the new owner's row; 3ca367ad80 fix(tui_gateway): a chat restored under a new runtime takes over its own detached lease; f5d1926110 test(agent): pin the eviction policy arithmetic directly; 723e3fb9ae docs(computer-use): screenshot eviction fires at the provider limit, not keep-3.
- The main..local range shows commits reachable from local but not main, headed by b41e80da52 Merge remote-tracking branch 'origin/main' into local.
- Next main..local commits: 1cf939c362 Merge remote-tracking branch 'origin/main' into local; 3705dbc6e3 Merge remote-tracking branch 'origin/main' into local; 850578929f merge: resolve conflicts with local for session/bluebubbles; 99942cf91b feat: sidebar profile/connection switching + statusbar items + TUI tools.

## Concepts
- Git branch divergence
- git merge-base ancestry check
- git log commit ranges
- tui_gateway lease management
- computer-use eviction policy

_Importance: 4 · Confidence: 1_
