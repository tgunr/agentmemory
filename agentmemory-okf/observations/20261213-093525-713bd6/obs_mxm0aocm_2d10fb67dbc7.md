---
type: CommandRun
title: Inspect Hermes install layout, runtime binaries, and restart state
description: Diagnostic terminal command listing ~/.hermes metadata, exit code 0
resource: agentmemory://observation/obs_mxm0aocm_2d10fb67dbc7
tags: ["Hermes agent installation layout", "pending restart state", "git install method", "runtime binary inspection", "Hermes 安装目录结构", "commandrun"]
timestamp: 2026-12-13T15:36:21.190349+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes agent installation directory structure, revealing three installs with 977a2b64e85cdb79 being the current one, plus the hermes and hermes-acp binaries, install method (git), and a pending restart request that was delivered to Telegram and email targets. This is diagnostic information relevant to understanding the runtime state and whether a restart is outstanding.

## Facts
- ~/.hermes/installs/ contains three install dirs: 977a2b64e85cdb79 (modified Dec 13 09:31, active), adec73681f2cc6e4 (Nov 14), d4bce5d81b007074 (Dec 4)
- Install 977a2b64e85cdb79 contains: .install.lock, bootstrap/, environments/, facts.json (797 bytes), inputs/, leases/, locks/, pm-runtime/, test-environment/
- ~/.hermes/hermes-agent/.hermes/bin/ contains executables hermes (7582 bytes) and hermes-acp (7584 bytes), both modified Dec 13 09:12
- ~/.hermes/.install_method contains "git"
- ~/.hermes/.restart_pending.json: requested_at 1797101476.3305678, via_service true, detached false, delivered_targets [[telegram, 7451734548, null], [email, davec@polymicro.net, null]]
- ~/.hermes/.last-hermes-start is 1786705831
- Command exited with code 0 and no error

## Concepts
- Hermes agent installation layout
- pending restart state
- git install method
- runtime binary inspection
- Hermes 安装目录结构

## Files
- `~/.hermes/installs/`
- `~/.hermes/installs/977a2b64e85cdb79/`
- `~/.hermes/installs/977a2b64e85cdb79/facts.json`
- `~/.hermes/hermes-agent/.hermes/bin/hermes`
- `~/.hermes/hermes-agent/.hermes/bin/hermes-acp`
- `~/.hermes/.install_method`
- `~/.hermes/.restart_pending.json`
- `~/.hermes/.last-hermes-start`

_Importance: 4 · Confidence: 1_
