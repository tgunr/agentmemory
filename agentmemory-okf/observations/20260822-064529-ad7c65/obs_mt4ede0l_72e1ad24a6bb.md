---
type: CommandRun
title: Test shell $1 substitution bug in cli.py
description: Verified buggy vs fixed replacement of "$1" in command template
resource: agentmemory://observation/obs_mt4ede0l_72e1ad24a6bb
tags: ["shell argument substitution", "shlex.quote", "cli.py command template", "commandrun"]
timestamp: 2026-08-22T13:11:41.875043+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A Python test simulated the current buggy cli.py behavior versus a proposed fix for shell argument substitution. The buggy version replaces only $1 inside a quoted template, causing the shell to mishandle surrounding quotes and produce a malformed command. The fixed version replaces the entire "$1" token with shlex.quote(), correctly passing multi-word user input as a single argument.

## Facts
- Bug: cli.py replaces bare $1 but leaves surrounding quotes, breaking shell parsing of user_args
- Fix: replace the full "$1" (including quotes) with shlex.quote(user_args)
- user_args tested: hermes update show warnings, should i be concerned?
- Buggy command produced literal single quotes around the argument: "'hermes update show warnings, should i be concerned?'"
- Fixed command passed argument cleanly: 'hermes update show warnings, should i be concerned?'
- Command template: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"

## Concepts
- shell argument substitution
- shlex.quote
- cli.py command template

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
