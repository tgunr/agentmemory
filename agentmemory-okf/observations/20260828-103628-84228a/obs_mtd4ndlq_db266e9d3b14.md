---
type: CommandRun
title: Inspect pro.local Hermes.app and hermes-agent source
description: Remote inspection of running Hermes application and local repository state
resource: agentmemory://observation/obs_mtd4ndlq_db266e9d3b14
tags: ["remote execution", "SSH", "macOS app inspection", "desktop source code", "connection-switcher", "profile-rail", "commandrun"]
timestamp: 2026-08-28T15:49:27.321552+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

The command executed a remote SSH script on pro.local to verify the running version of Hermes.app and inspect the presence and contents of the hermes-agent desktop source code. The results confirm the repository is present and contain specific desktop components like ConnectionSwitcher and ProfileRail.

## Facts
- Hermes.app version is 0.0.1
- hermes-agent repository exists at /Users/davec/.hermes/hermes-agent
- Latest git commit is 1bbb6e5bc from 2026-08-25
- ConnectionSwitcher component located in apps/desktop/src/app/chat/sidebar/connection-switcher.tsx and apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- ProfileRail references found in apps/desktop/src/app/chat/sidebar/ directory

## Concepts
- remote execution
- SSH
- macOS app inspection
- desktop source code
- connection-switcher
- profile-rail

## Files
- `/Users/davec/.hermes/hermes-agent`
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
