---
type: FileRead
title: Read command/slash RPC contracts in tools_commands.py
description: Lines 180-299: cli.exec, commands.catalog, command.resolve, command.dispatch, slash.exec schemas
resource: agentmemory://observation/obs_mumzwtah_fa31b8635541
tags: ["RPC contract definitions", "slash command dispatch", "WireEnum", "command catalog / completion metadata", "tui_gateway", "Pydantic models", "fileread"]
timestamp: 2026-09-29T18:14:13.575072+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Reading the command-related RPC contract definitions in the TUI gateway: cli.exec invocation, the commands.catalog completion metadata shape, command.resolve, command.dispatch's structured directive (DispatchType), and slash.exec's dual output mode. These schemas define the wire protocol between the Python gateway and the TypeScript frontend (apps/shared/src/slash.ts), so they matter for any change to slash-command handling or completion menus.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/tools_commands.py, read with offset 180, limit 120.
- cli.exec method is registered with CliExecParams/CliExecResult; doc: runs `hermes <argv>` non-interactively and captures output; `blocked` field explains a refusal.
- CliExecParams/CliExecResult fields end at line 180 with `hint: str | None = None`.
- CommandsCatalogParams: session_id (optional), profile (optional). CommandsCatalogResult: pairs (list[list[str]]), sub (dict[str, list[str]]), canon (dict[str, str]), commands (dict[str, CommandCatalogMeta]), categories (list[CommandCategory]), skills (dict[str, SkillCatalogEntry]), skill_count (int), warning (str).
- ArgumentMode WireEnum values: options, text, mixed. CommandCatalogMeta: argument_mode (ArgumentMode|None), desktop (str|None). CommandCategory: name + pairs list[list[str]]. SkillCatalogEntry: usage int = 0, origin str = "local".
- CommandsCatalogParams/method "commands.catalog" doc: categorized slash metadata (registry, quick, plugin, skill) for completion menus.
- CommandResolveParams: name (optional), profile (optional); CommandResolveResult: canonical, description, category — method "command.resolve" (canonical registry command for a name or alias).
- DispatchType WireEnum values: exec, alias, plugin, send, skill, prefill; docstring notes apps/shared/src/slash.ts::parseCommandDispatch branches on this type.
- CommandDispatchParams: name (required), arg, session_id, profile; CommandDispatchResult fields: type, output, target, message, notice, display, name, status.
- CommandDispatchResult contract: exec/plugin carry `output`; alias carries `target`; send/prefill/skill carry `message`; UIs render `display`, never `message`.
- Method "command.dispatch": runs a quick/plugin/bundle/skill/built-in slash command and returns a structured directive.
- SlashExecParams: session_id (required), command (required), profile (optional); SlashExecResult carries output/warning for plain worker/plugin text, or the DispatchType directive fields (type, target, message, notice) when rerouted to command.dispatch. Output was truncated at line 299.

## Concepts
- RPC contract definitions
- slash command dispatch
- WireEnum
- command catalog / completion metadata
- tui_gateway
- Pydantic models

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/tools_commands.py`

_Importance: 5 · Confidence: 1_
