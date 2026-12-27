---
type: CommandRun
title: Inspected TUI slash and bang command paths
description: Explored gateway slash handling and read prompt/bang test excerpts
resource: agentmemory://observation/obs_mufmurmd_1dcc669b2ed6
tags: ["TUI gateway", "slash commands", "prompt submission", "bang shell", "skill invocation replay", "gateway runner", "commandrun"]
timestamp: 2026-09-24T14:34:19.856316+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The command inspected where slash-prefixed prompts and bang shell commands are handled. TUI slash execution appears centralized in methods_tools.slash.exec, while prompt.submit has no slash dispatch except skill invocation replay expansion; bang behavior is covered by gateway tests.

## Facts
- Only tui_gateway/methods_tools.py:945 defines @method("slash.exec") among tui_gateway modules.
- tui_gateway/methods_prompt.py prompt.submit sanitizes text, checks _typed_stop_phrase_response, then performs session handling.
- In methods_prompt.py, slash-related handling appears only as _expand_skill_invocation_for_replay at line 619.
- Prompt submit lines 564-610 include hidden display_kind whitelisting and title_preview metadata before the typed stop phrase check.
- tests/gateway/test_bang_shell.py begins test_bang_shell_short_circuits_idle_commands using a mocked GatewayRunner.

## Concepts
- TUI gateway
- slash commands
- prompt submission
- bang shell
- skill invocation replay
- gateway runner

## Files
- `tui_gateway/methods_tools.py`
- `tui_gateway/methods_prompt.py`
- `tests/gateway/test_bang_shell.py`

_Importance: 3 · Confidence: 1_
