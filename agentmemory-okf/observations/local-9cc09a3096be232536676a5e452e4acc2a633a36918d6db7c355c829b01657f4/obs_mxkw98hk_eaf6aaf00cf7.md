---
type: CommandRun
title: hermes skills CLI help lists all skill management subcommands
description: Terminal command hermes skills --help executed successfully and returned the full CLI usage reference
resource: agentmemory://observation/obs_mxkw98hk_eaf6aaf00cf7
tags: ["hermes skills CLI", "skill registry management", "skills.sh and ClawHub registries", "commandrun"]
timestamp: 2026-12-12T20:55:29.336863+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

The agent ran hermes skills --help to discover the skill management interface. The command completed successfully and revealed a comprehensive CLI for finding, installing, auditing, configuring, and publishing skills across multiple registries. This is useful reference for later skill-related tasks.

## Facts
- Command run: hermes skills --help 2>& | head -60; exit code 0; duration 30166 ms; no error.
- The hermes skills command searches, installs, inspects, audits, configures, and manages skills from skills.sh, well-known agent skill endpoints, GitHub, ClawHub, and other registries.
- Positional subcommands include trust, untrust, browse, search, install, inspect, list, check, update, audit, uninstall, reset, list-modified, diff, opt-out, opt-in, repair-official, publish, snapshot, tap, and config.
- reset clears a bundled skill's user-modified tracking so updates work again; list-modified lists edited bundled skills that hermes update keeps; diff compares a local copy against the stock version.
- browse shows paginated available skills; inspect previews a skill without installing; check checks installed hub skills for updates; update updates them; audit re-scans installed hub skills.

## Concepts
- hermes skills CLI
- skill registry management
- skills.sh and ClawHub registries

_Importance: 2 · Confidence: 1_
