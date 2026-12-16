---
type: discovery
title: Environment and Project Structure Inspection
description: Investigating Python environment and package manager configuration
resource: agentmemory://observation/obs_mwjck6r0_f4311577b37e
tags: ["Python virtualenv", "pnpm monorepo", "argparse subparsers", "package.json scripts", "discovery"]
timestamp: 2026-11-16T14:16:39.376611+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 4
confidence: 1
---
# Summary

The agent inspected the local development environment, identifying the Python interpreter in the virtual environment and analyzing the project's package.json scripts. This provides clarity on how to install dependencies (pnpm) and how the CLI architecture is structured.

## Facts
- Python version is 3.14.7 (Clang 22.1.3)
- Project uses pnpm for dependency management, with strict version pinning via pm/lock.json
- CLI subcommands are implemented using argparse subparsers in pm/cli.py
- Project follows a monorepo structure with web, tui, and desktop packages

## Concepts
- Python virtualenv
- pnpm monorepo
- argparse subparsers
- package.json scripts

## Files
- `~/.hermes/hermes-agent/.venv/bin/python`
- `~/.hermes/hermes-agent/pm/cli.py`
- `~/.hermes/hermes-agent/package.json`

_Importance: 4 · Confidence: 1_
