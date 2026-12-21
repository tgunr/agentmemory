---
type: file_edit
title: Clarify Hermes config guard scope and -p write trap
description: Updated hermes-config-layering skill after verifying which config.yaml files the patch/write_file tools block
resource: agentmemory://observation/obs_mta0tfad_479cece81937
tags: ["Hermes config layering", "hermes CLI config set", "profile config", "security-sensitive config guard", "patch tool restrictions", "file_edit"]
timestamp: 2026-08-26T11:38:52.450540+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 6
confidence: 1
---
# Summary

A patch revised the Hermes config-layering skill to correct an oversimplified claim that patch/write_file are blocked on all config.yaml files. The update documents that only the global config is guarded, that profile configs can be edited directly, and that `hermes config set -p` writes globally despite the flag. These verified gotchas prevent agents from silently modifying the wrong config layer.

## Facts
- Direct file edits are blocked ONLY on the global ~/.hermes/config.yaml; patch/write_file refuse it with "Agent cannot modify security-sensitive configuration. Edit directly or use 'hermes config'."
- Profile configs (~/.hermes/profiles/<name>/config.yaml) are NOT guarded — patch/write_file edit them directly and succeed; verified 2026-08-26 when restoring quick_commands entries into profiles/default/config.yaml via patch worked (only the root file was refused).
- `hermes config set -p <profile> ...` silently ignores -p for the write target and writes to the GLOBAL config; verified 2026-08-26 with `hermes -p default config set quick_commands.tq14 ...` printing "Set ... in /Users/davec/.hermes/config.yaml".
- To change a profile's config, edit profiles/<name>/config.yaml directly (patch/write_file/terminal Python); `hermes config get -p <profile>` DOES read the profile, so -p is safe for reads but a trap for writes.

## Concepts
- Hermes config layering
- hermes CLI config set
- profile config
- security-sensitive config guard
- patch tool restrictions

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md`

_Importance: 6 · Confidence: 1_
