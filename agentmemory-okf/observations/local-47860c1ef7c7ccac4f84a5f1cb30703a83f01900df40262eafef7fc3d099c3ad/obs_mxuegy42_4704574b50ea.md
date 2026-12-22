---
type: CommandRun
title: hermes gateway --help output inspected
description: Terminal command listing gateway subcommands and options
resource: agentmemory://observation/obs_mxuegy42_4704574b50ea
tags: ["CLI gateway management", "hermes gateway subcommands", "command-line help inspection", "commandrun"]
timestamp: 2026-12-19T12:35:17.810858+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

The agent ran hermes gateway --help to enumerate available gateway management subcommands and global options. The command succeeded, revealing subcommands for running, attaching, servicing, installing, and migrating the messaging gateway, plus an --accept-hooks flag for non-interactive shell hook approval.

## Facts
- Command: hermes gateway --help 2&>1 | head -40
- Exit code: 0, status: ok, duration: 2517 ms
- Subcommands: run, ensure, attach, service-status, tickets, start, stop, restart, status, install, uninstall, list, setup, migrate-legacy, migrate, enroll
- Options: -h/--help, --accept-hooks (HERMES_ACCEPT_HOOKS=1 / hooks_auto_accept: true)
- Tool call ID: call_e3d352470573786f992342f5

## Concepts
- CLI gateway management
- hermes gateway subcommands
- command-line help inspection

_Importance: 4 · Confidence: 1_
