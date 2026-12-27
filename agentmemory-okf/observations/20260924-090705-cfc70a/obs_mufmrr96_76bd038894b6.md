---
type: CommandRun
title: Searched for gateway send patterns in desktop composer
description: Explored how desktop chat composer sends prompts via gateway, plus bang handling in tui_gateway
resource: agentmemory://observation/obs_mufmrr96_76bd038894b6
tags: ["gateway request", "desktop composer", "test mocking", "requestGatewayForAgent", "commandrun"]
timestamp: 2026-09-24T14:31:59.412657+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

Ran a terminal search to understand how the desktop composer sends messages and whether tui_gateway handles "bang" commands. The bang search found nothing in the Python tui_gateway files. The desktop composer uses requestGateway/requestGatewayForAgent across several test files and hooks, with use-composer-draft.test.tsx injecting a vi.fn() requestGateway into useComposerActions. This confirms the desktop composer communicates with the gateway through requestGatewayForAgent rather than a direct sendMessage/submitPrompt API.

## Facts
- Grep for "bang"/"!" in tui_gateway/prompt_turn.py, methods_prompt.py, methods_slash.py returned no matches
- 10 files in apps/desktop/src/app/chat/composer reference requestGateway/gateway/submitPrompt/sendMessage/sendPrompt
- requestGateway/requestGatewayForAgent appears in test files under status-stack/ and hooks/use-composer-draft.test.tsx
- use-composer-draft.test.tsx line 233 passes requestGateway: vi.fn() to useComposerActions
- Test files mock requestGatewayForAgent with mockResolvedValue/mockImplementation

## Concepts
- gateway request
- desktop composer
- test mocking
- requestGatewayForAgent

## Files
- `tui_gateway/prompt_turn.py`
- `tui_gateway/methods_prompt.py`
- `tui_gateway/methods_slash.py`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-draft.test.tsx`
- `apps/desktop/src/app/chat/composer/status-stack/subagent-controls.test.tsx`
- `apps/desktop/src/app/chat/composer/status-stack/subagent-hydration.test.tsx`
- `apps/desktop/src/app/chat/composer/status-stack/hidden-pane-subagent-polls.test.tsx`

_Importance: 4 · Confidence: 1_
