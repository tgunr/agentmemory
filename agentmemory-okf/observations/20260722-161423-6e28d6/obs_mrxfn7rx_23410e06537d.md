---
type: CommandRun
title: Git status: 23 modified files, 1022 insertions across desktop/TUI/gateway
description: Uncommitted working-tree state in hermes-agent monorepo
resource: agentmemory://observation/obs_mrxfn7rx_23410e06537d
tags: ["git status/diff workflow", "slash commands", "i18n localization", "profile switching", "BlueBubbles gateway", "monorepo structure", "commandrun"]
timestamp: 2026-07-23T11:33:14.394492+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

The agent inspected the git working tree of the hermes-agent monorepo from the apps/desktop directory, revealing 23 modified files and one untracked test file. The changes span the desktop app (slash commands, profile switcher, i18n, session store), the TUI, the Python CLI, and the BlueBubbles gateway platform with substantial new tests. This provides a snapshot of in-progress feature work, likely a /route command plus profile-switching and BlueBubbles enhancements.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent/apps/desktop: git status --short && git diff --stat (exit_code 0)
- 23 files changed, 1022 insertions(+), 29 deletions(-)
- Untracked new file: ../../tests/cli/test_route_command.py
- Largest changes: tests/gateway/test_bluebubbles.py (+368), gateway/platforms/bluebubbles.py (+161), profile-switcher.tsx (+134), styles.css (+74), slash.ts (+69), store/session.ts (+59), store/session.test.ts (+56)
- Desktop modified: profile-switcher.tsx, use-prompt-actions/slash.ts, i18n (en/ja/zh/zh-hant/types), lib/desktop-slash-commands(.test).ts, store/profile.ts, store/session(.test).ts, styles.css
- Root/other modified: cli.py (+35), hermes_cli/commands.py (+2), package.json, gateway/platforms/bluebubbles.py, tests/gateway/test_bluebubbles.py
- ui-tui modified: src/app/interfaces.ts, uiStore.ts, useConfigSync.ts, components/appChrome.tsx (+21), appLayout.tsx
- Work appears to concern a new /route slash command (desktop i18n + CLI route command test) and profile switching, plus BlueBubbles gateway work

## Concepts
- git status/diff workflow
- slash commands
- i18n localization
- profile switching
- BlueBubbles gateway
- monorepo structure

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/styles.css`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_bluebubbles.py`
- `/Users/davec/.hermes/hermes-agent/tests/cli/test_route_command.py`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`
- `/Users/davec/.hermes/hermes-agent/package.json`

_Importance: 4 · Confidence: 1_
