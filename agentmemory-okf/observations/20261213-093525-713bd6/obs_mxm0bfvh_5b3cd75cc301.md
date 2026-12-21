---
type: CommandRun
title: Hermes update check skipped sync and excluded plugins by version
description: Post-tool terminal inspection of Hermes update logs and receipts
resource: agentmemory://observation/obs_mxm0bfvh_5b3cd75cc301
tags: ["Hermes agent update", "upstream sync", "plugin compatibility", "version pinning", "commandrun"]
timestamp: 2026-12-13T15:36:56.861680+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 2
confidence: 1
---
# Summary

The agent inspected Hermes update logs and receipts after an update attempt. The update preserved a divergent fork by skipping upstream sync and deferred several plugins because of Hermes version requirements. Those plugins remain active but need a Hermes upgrade or compatibility handling before they rejoin updates.

## Facts
- Terminal command ran `tail -60 ~/.hermes/logs/update.log` and listed the latest entries in `~/.hermes/logs/update_receipts/`.
- The update log shows the fork has 15 commits not on upstream, so upstream sync was skipped to preserve local changes; it suggested `git pull upstream main` if upstream changes are wanted.
- Plugins `google` and `hermes-mobile-app-connector` were left out of the update because they require Hermes >=0.23.6, while running Hermes is 0.22.5.
- Plugin `qqbot` was left out because it requires Hermes >=0.23.4, while running Hermes is 0.22.5.
- Excluded plugins stayed enabled and are noted to rejoin once Hermes reports an accepted version; exclusions appeared for `/Users/davec/.hermes` and profiles including `ai`, `cc`, `designer`, `ollama`, and `systems`, with output truncated after that.

## Concepts
- Hermes agent update
- upstream sync
- plugin compatibility
- version pinning

## Files
- `/Users/davec/.hermes/logs/update.log`
- `/Users/davec/.hermes/logs/update_receipts/`

_Importance: 2 · Confidence: 1_
