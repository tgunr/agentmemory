---
type: CommandRun
title: Grep process_command and quick_command in cli.py
description: Searched Hermes agent CLI for command processing and quick command dispatch logic
resource: agentmemory://observation/obs_mt4dpdz5_5535ead9be68
tags: ["command pattern", "quick commands", "shell execution", "commandrun"]
timestamp: 2026-08-22T12:53:02.078354+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Ran a grep on cli.py to locate process_command and quick_command references. Results show the command processing entry point at line 11771, quick command lookup and shell execution logic around lines 12331-12348, and alias handling via recursive process_command calls at line 12381. This maps the core command dispatch flow used by the interactive loop.

## Facts
- cli.py:11771 defines def process_command(self, command: str) -> bool
- cli.py:12331-12333 retrieves quick_commands from config and matches base_cmd.lstrip("/") against them
- cli.py:12348 notes shell=True is intentional because quick_commands are user-defined
- cli.py:12381 recursively calls self.process_command(aliased_command) for aliases
- cli.py:9381-9384 displays configured quick commands in the help output
- File path: /Users/davec/.hermes/hermes-agent/cli.py

## Concepts
- command pattern
- quick commands
- shell execution

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
