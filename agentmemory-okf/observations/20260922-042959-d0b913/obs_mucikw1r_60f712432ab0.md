---
type: Search
title: Search for session stage and command-return patterns in openwarp
description: Ran search_files over /Users/davec/Work/openwarp matching session.*stage|command-return|cmd.*return|launch_modal|openwarp_launch
resource: agentmemory://observation/obs_mucikw1r_60f712432ab0
tags: ["TUI bootstrap state", "Starting shell indicator", "is_bootstrapped / PostBootstrapPrecmd", "inline_process_owns_input", "search"]
timestamp: 2026-09-22T10:11:22.044250+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A pattern search across the openwarp repository found 232 matches for session/command-return/launch-related terms. The primary match reveals a detailed TUI bootstrap specification (APP-4881) governing the "Starting shell..." indicator, input editor behavior during shell bootstrap, and exclusions for long-running commands. Cross-file references point to TUI terminal model, test fixtures, and GUI prompt rendering helpers, indicating this is an architectural investigation into bootstrap state semantics.

## Facts
- Search returned 232 total matches across multiple files
- Top result is agents/specs/APP-4881-tui-starting-shell-indicator.md describing TUI bootstrap behavior including the "Starting shell..." indicator
- Spec details: while bootstrapping, the input editor renders above a "Starting shell..." line; Enter does not submit; draft persists across BootstrapPrecmdDone; ctrl-c clears draft and arms exit confirmation
- Long-running commands (TuiInputTarget::Pty via inline_process_owns_input) are excluded from the bootstrap indicator UI
- Related files referenced: crates/warp_tui/src/test_fixtures.rs (add_test_terminal_session), app/src/terminal/prompt_render_helper.rs (prompt_working_dir / bootstrapping_shell_message), app/src/ai/blocklist/agent_view/agent_message_bar.rs (BootstrappingMessageProducer), app/src/terminal/model/bootstrap.rs (is_bootstrapped/is_done), app/src/terminal/model/blocks.rs (is_bootstrapping_precmd_done/reinit_shell)
- GUI desktop client is unchanged; change is TUI-only

## Concepts
- TUI bootstrap state
- Starting shell indicator
- is_bootstrapped / PostBootstrapPrecmd
- inline_process_owns_input

## Files
- `/Users/davec/Work/openwarp/agents/specs/APP-4881-tui-starting-shell-indicator.md`
- `/Users/davec/Work/openwarp/crates/warp_tui/src/test_fixtures.rs`
- `/Users/davec/Work/openwarp/app/src/terminal/prompt_render_helper.rs`
- `/Users/davec/Work/openwarp/app/src/ai/blocklist/agent_view/agent_message_bar.rs`
- `/Users/davec/Work/openwarp/app/src/terminal/model/bootstrap.rs`
- `/Users/davec/Work/openwarp/app/src/terminal/model/blocks.rs`

_Importance: 5 · Confidence: 1_
