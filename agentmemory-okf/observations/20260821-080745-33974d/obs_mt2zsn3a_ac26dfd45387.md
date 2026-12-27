---
type: FileRead
title: /route slash command surfacing notes
description: Skill reference explaining how to make the /route slash command first-class in the Hermes CLI
resource: agentmemory://observation/obs_mt2zsn3a_ac26dfd45387
tags: ["slash command", "CLI dispatch", "command registry", "subprocess router", "autocomplete surfacing", "fileread"]
timestamp: 2026-08-21T13:35:53.058592+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 2
confidence: 1
---
# Summary

The skill reference explains that making /route executable through a quick command does not surface it in any user-facing slash surfaces. It prescribes adding a CommandDef, a process_command() dispatch branch, and keeping the quick command entry, then verifying with a targeted pytest run. This matters because future user-facing slash commands must follow the same registry-plus-dispatch update pattern to be invocable.

## Facts
- A quick_commands: route entry in config.yaml makes /route executable but does not surface it in autocomplete, /commands, Telegram menus, Slack native slashes, or CLI help.
- Fix touches three places: add a CommandDef named route with description "Show a prompt-time routing recommendation: task type, provider, and model" under the Tools & Skills section in hermes_cli/commands.py.
- cli.py needs a branch in HermesCLI.process_command() that parses an optional <prompt> argument from cmd_original, prints usage and returns True when missing, otherwise runs scripts/router.py via subprocess.run and prints stdout/stderr with _console_print(_rich_text_from_ansi(...)).
- Keep the existing quick_commands: route entry in config.yaml so the router remains invokable in gateway/messaging paths that still use quick command dispatch.
- Verification runs pytest on tests/hermes_cli/test_commands.py classes TestCommandRegistry, TestResolveCommand, TestDerivedDicts, TestGatewayKnownCommands, TestGatewayHelpLines, and TestTelegramBotCommands, plus tests/cli/test_shell_command.py and tests/cli/test_quick_commands.py.
- Pitfall: forgetting the process_command() update gives autocomplete but no invocation behavior.

## Concepts
- slash command
- CLI dispatch
- command registry
- subprocess router
- autocomplete surfacing

## Files
- `hermes_cli/commands.py`
- `cli.py`
- `config.yaml`
- `scripts/router.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/slash-command-surfacing.md`

_Importance: 2 · Confidence: 1_
