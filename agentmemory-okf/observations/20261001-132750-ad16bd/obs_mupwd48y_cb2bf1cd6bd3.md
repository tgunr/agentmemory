---
type: CommandRun
title: Inspect hermes profile describe CLI options
description: Ran hermes profile describe --help in the home directory
resource: agentmemory://observation/obs_mupwd48y_cb2bf1cd6bd3
tags: ["hermes CLI", "profile describe", "profile description generation", "auxiliary LLM", "CLI options", "commandrun"]
timestamp: 2026-10-01T18:58:14.333312+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 1
confidence: 1
---
# Summary

The agent inspected the help output for the hermes profile describe command. It learned how to set or auto-generate profile descriptions and how the sweep and overwrite flags behave. This helps understand profile description workflows in the hermes CLI.

## Facts
- Command: cd ~ && hermes profile describe --help 2>&1 | head -25; exit code 0.
- Usage: hermes profile describe [-h] [--text TEXT] [--auto] [--overwrite] [profile_name].
- profile_name is optional; omitting it with --all --auto can sweep profiles.
- --text sets the description to exact text and overwrites any existing description.
- --auto auto-generates a description via the auxiliary LLM using auxiliary.profile_describer.
- --overwrite with --auto replaces user-authored descriptions too; by default it only fills missing or previously auto descriptions.
- --all with --auto runs on every profile missing a description.

## Concepts
- hermes CLI
- profile describe
- profile description generation
- auxiliary LLM
- CLI options

_Importance: 1 · Confidence: 1_
