---
type: CommandRun
title: Checked local Amazon Access environments and config
description: Searched common venv, Hermes, and source locations
resource: agentmemory://observation/obs_my1e9olk_72cfe473f5a6
tags: ["virtualenv", "Amazon Access", "project discovery", "commandrun"]
timestamp: 2026-12-24T10:04:02.120094+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The command inspected likely local locations for the Amazon Access project and related virtual environments. It found an active-style venv with Amazon Access and Amazon Orders binaries, plus a Hermes config directory, but no source tree or alternate read-only venv at the checked paths.

## Facts
- ~/.venvs/amazon-access/bin exists and contains amazon-access, amazon-orders, and playwright executables
- ~/.venvs/amz-readonly had no visible contents or does not exist
- ~/.hermes/amazon-access contains config.toml and run.lock
- No ~/sources/amazon-access directory contents were returned
- No amazon_access directory was found within four levels of the home directory

## Concepts
- virtualenv
- Amazon Access
- project discovery

## Files
- `~/.venvs/amazon-access/bin`
- `~/.hermes/amazon-access/config.toml`
- `~/.hermes/amazon-access/run.lock`

_Importance: 2 · Confidence: 1_
