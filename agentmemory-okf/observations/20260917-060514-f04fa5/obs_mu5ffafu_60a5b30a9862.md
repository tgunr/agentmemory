---
type: FileRead
title: Read multi-profile gateway documentation
description: Reviewing migration and automation logic for Hermes gateways
resource: agentmemory://observation/obs_mu5ffafu_60a5b30a9862
tags: ["gateway multiplexing", "profile migration", "service manager boundaries", "automated updates", "hermes gateway migrate", "fileread"]
timestamp: 2026-09-17T11:08:38.679826+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 5
confidence: 1
---
# Summary

The user read the user guide regarding multi-profile gateway multiplexing. The document outlines how to migrate from standalone gateways to a multiplexed model and details the specific conditions under which `hermes update` will or will not perform this migration automatically.

## Facts
- Migration from per-profile to multiplexed gateways can be done via `hermes gateway migrate --multiplex`.
- `hermes update` automatically migrates profiles if they share the same UNIX user, service domain, and profiles tree.
- Automatic migration is skipped if boundaries like different service managers, different UNIX users, or different `HERMES_HOME` paths are detected.
- Users can opt out of automatic migration by setting `gateway.auto_multiplex_migration: false` on the default profile.
- A dry-run command `hermes gateway migrate --multiplex --dry-run` is available to preview changes.

## Concepts
- gateway multiplexing
- profile migration
- service manager boundaries
- automated updates
- hermes gateway migrate

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/multi-profile-gateways.md`

_Importance: 5 · Confidence: 1_
