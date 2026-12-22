---
type: Search
title: Grep for slash.exec / command.dispatch routing in desktop client
description: Exploratory grep in ~/.hermes/hermes-agent/apps/desktop/src for slash-exec RPC usage
resource: agentmemory://observation/obs_mt4iddz4_bc8641e3b4c3
tags: ["slash.exec gateway RPC", "command.dispatch fallback", "prompt actions routing", "session.compress 120s timeout", "requestGateway mock testing", "search"]
timestamp: 2026-08-22T15:03:40.284457+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A targeted grep was run to map how the desktop client invokes slash commands, revealing that slash.exec and command.dispatch are gateway RPC methods rather than REST calls. The dominant references are in use-prompt-actions tests, which pin down when slash.exec is used versus session.compress or no dispatch at all. This matters for keeping prompt-action routing behavior consistent with its existing test expectations.

## Facts
- Searched ~/.hermes/hermes-agent/apps/desktop/src with grep -rn for slash.exec, command.dispatch, slashExec, dispatchSlash across .ts and .tsx files, limited to 20 matching lines.
- slash.exec and command.dispatch are gateway/RPC methods invoked via a requestGateway mock in tests, not direct REST endpoints.
- use-prompt-actions/index.test.tsx asserts routes use slash.exec (e.g. command: 'title' at line 308, command: 'compress' at line 847) and that other paths must NOT call slash.exec or command.dispatch (lines 262-269, 560-561, 599-600, 656-657).
- use-prompt-actions/index.test.tsx line 618 covers a route through session.compress with a 120s timeout that renders the summary instead of slash.exec.
- Line 1001 test verifies that a slash.exec failure is surfaced when command.dispatch only returns a "not a quick/plugin/skill command" error.
- Line 454 asserts call sequence ['session.resume', 'slash.exec']; line 493 asserts slash.exec is absent in that case.
- use-model-controls.test.tsx line 269 expects requestGateway not to be called with 'slash.exec'; model-menu-panel.test.tsx line 83 comments that menu selection is not a one-shot command.dispatch that reverts after a turn.

## Concepts
- slash.exec gateway RPC
- command.dispatch fallback
- prompt actions routing
- session.compress 120s timeout
- requestGateway mock testing

## Files
- `apps/desktop/src/app/session/hooks/use-prompt-actions/index.test.tsx`
- `apps/desktop/src/app/session/hooks/use-model-controls.test.tsx`
- `apps/desktop/src/app/shell/model-menu-panel.test.tsx`

_Importance: 5 · Confidence: 1_
