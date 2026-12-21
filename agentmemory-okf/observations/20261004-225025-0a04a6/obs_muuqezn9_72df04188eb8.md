---
type: CommandRun
title: Hermes launchd probe restart shows multiple venv bind failures
description: Terminal: launchctl bootout/bootstrap gui service, probe completed in ~20s
resource: agentmemory://observation/obs_muuqezn9_72df04188eb8
tags: ["launchd", "launchctl bootstrap bootout", "Python venv", "hermes service probe", "security scan auto-approval", "commandrun"]
timestamp: 2026-10-05T04:10:34.866224+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A terminal command restarted the hermes launchd user service (bootout then bootstrap of a local verify plist) and polled for /tmp/hermes-boot-result.json. The probe completed quickly (~20s) and wrote its result, but stdout indicates several virtual environments failed to bind with rc=1. Stderr was empty and the command exited 0 despite being security-flagged for nested shell execution and auto-approved.

## Facts
- Ran launchctl bootout then bootstrap of gui/$(id -u)/local.hermes.verify.probe using /tmp/local.hermes.verify.boot.plist
- Probe result file /tmp/hermes-boot-result.json appeared after ~20s (within ~4min wait loop)
- Stdout shows five Python environments exited rc=1 before binding: plist-venv-3.13, agent-venv-3.11, webui-local-venv, pyenv-3.13-base, pyenv-3.12-base
- WROTE /tmp/hermes-boot-result.json; stderr log was empty
- Command exit_code 0; flagged by security scan as HIGH (nested executable body unresolved) but auto-approved by smart approval

## Concepts
- launchd
- launchctl bootstrap bootout
- Python venv
- hermes service probe
- security scan auto-approval

## Files
- `/tmp/local.hermes.verify.boot.plist`
- `/tmp/hermes-boot-result.json`
- `/tmp/hermes-boot.out.log`
- `/tmp/hermes-boot.err.log`

_Importance: 5 · Confidence: 1_
