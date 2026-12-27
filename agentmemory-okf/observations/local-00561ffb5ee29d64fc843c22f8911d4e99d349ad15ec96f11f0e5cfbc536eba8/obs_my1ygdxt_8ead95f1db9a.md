---
type: CommandRun
title: Audited Hermes config backups for password usage
description: execute_code batch searched config backups and related Hermes files
resource: agentmemory://observation/obs_my1ygdxt_8ead95f1db9a
tags: ["credential exposure", "secret management", "Hermes config audit", "commandrun"]
timestamp: 2026-12-24T19:29:07.217659+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 6
confidence: 1
---
# Summary

A security-oriented audit searched Hermes configuration backups for password entries. Most matches use environment-variable references, but at least one older backup contains a literal credential value, indicating potential secret exposure in backup files. The output truncation prevented review of the dashboard environment, systemd, and gateway-state checks.

## Facts
- Command completed successfully with no error.
- Searched password occurrences across /home/davec/.hermes/config.yaml.bak* and config.yaml.* files.
- Many backup config files contain password settings; most values appear to use ${HERM...} environment-variable interpolation.
- One older backup, config.yaml.bak-20260827-061040, contained a literal password value at line 196 rather than an environment reference.
- The captured output was truncated, so later command results were not visible.

## Concepts
- credential exposure
- secret management
- Hermes config audit

## Files
- `/home/davec/.hermes/config.yaml.bak-20260827-061040`

_Importance: 6 · Confidence: 1_
