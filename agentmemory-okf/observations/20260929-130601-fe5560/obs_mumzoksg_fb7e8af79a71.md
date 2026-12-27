---
type: CommandRun
title: Searched codebase for handle_bang_shell and HERMES_SESSION_PLATFORM references
description: execute_code ran search_files twice in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mumzoksg_fb7e8af79a71
tags: ["bang shell command handling", "HERMES_SESSION_PLATFORM context variable", "session contextvars", "CLI mixin architecture", "commandrun"]
timestamp: 2026-09-29T18:07:49.307927+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent executed code to search the Hermes agent codebase for two identifiers: handle_bang_shell (bang shell command handling) and HERMES_SESSION_PLATFORM (session platform context variable). The first search found the definition in cli_info_mixin.py and usage in runtime mixins plus test mocks. The second found widespread use across gateway platform code and session context modules, indicating HERMES_SESSION_PLATFORM is a key session-scoped environment/context variable used to route behavior by platform type.

## Facts
- search_files for 'handle_bang_shell' returned 20 matches across CLI and test files
- handle_bang_shell is defined in cli_info_mixin.py line 469 and called in cli_tui_runtime_mixin.py line 102 and cli_modal_mixin.py line 143
- Tests mock handle_bang_shell as lambda returning False in test_subagent_notification_display.py line 33
- search_files for 'HERMES_SESSION_PLATFORM' returned 40 matches across gateway and tools modules
- HERMES_SESSION_PLATFORM is referenced in gateway/platforms/base.py, tools/send_message_tool.py, tools/kanban_tools.py, tools/approval_context.py, gateway/session_context.py, tools/terminal_tool_background.py
- gateway/session_context.py line 41 lists HERMES_SESSION_PLATFORM among session context variables

## Concepts
- bang shell command handling
- HERMES_SESSION_PLATFORM context variable
- session contextvars
- CLI mixin architecture

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_bang_shell_mode.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_subagent_notification_display.py`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/base.py`
- `/Users/davec/.hermes/hermes-agent/tools/send_message_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/approval_context.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_context.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool_background.py`

_Importance: 5 · Confidence: 1_
