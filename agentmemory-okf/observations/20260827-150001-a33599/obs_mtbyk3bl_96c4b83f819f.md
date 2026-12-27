---
type: Observation
title: session-transfer quick command skill reference viewed
description: Tool: skill_view on references/quick-command-integration.md
resource: agentmemory://observation/obs_mtbyk3bl_96c4b83f819f
tags: ["Hermes quick commands", "session transfer", "config.yaml profile management", "skill reference documentation", "observation"]
timestamp: 2026-08-27T20:11:10.158127+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The agent viewed the session-transfer skill reference documentation, which details how to add a session transfer quick command to Hermes profiles via config.yaml. The reference provides YAML configuration syntax, command usage with session ID and source/target profiles, an automated Python setup script for global and per-profile installation, and verification steps. This matters because it defines the integration pattern for the session-transfer capability across Hermes profiles.

## Facts
- Skill name: session-transfer
- Reference file: references/quick-command-integration.md
- Quick command config uses type: exec pointing to ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@"
- Usage: /session-transfer <session_id> <source_profile> <target_profile>
- Examples include transferring session 20260706_175108_cf5f08 from default to cc, and 20260705_094146_58ca35 from work to develop
- Automated setup script adds the command to ~/.hermes/config.yaml and all profile config.yaml files under ~/.hermes/profiles/
- Verification: hermes --help | grep session-transfer or Tab completion in a Hermes session

## Concepts
- Hermes quick commands
- session transfer
- config.yaml profile management
- skill reference documentation

## Files
- `references/quick-command-integration.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 4 · Confidence: 1_
