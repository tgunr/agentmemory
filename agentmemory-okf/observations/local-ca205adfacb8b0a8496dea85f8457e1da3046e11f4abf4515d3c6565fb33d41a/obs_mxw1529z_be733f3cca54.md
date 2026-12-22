---
type: discovery
title: Cron jobs reference macOS paths; mirror and nightly scripts use $HOME
description: Post-tool-call terminal investigation of Hermes cron configs and shell scripts
resource: agentmemory://observation/obs_mxw1529z_be733f3cca54
tags: ["cron jobs", "path portability", "shell scripting", "discovery"]
timestamp: 2026-12-20T15:57:40.679461+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

Investigation found two cron jobs whose last_failure.detail fields still contain hardcoded macOS /Users/davec paths, which will not resolve on the current Linux host. The mirror and nightly shell scripts, by contrast, use $HOME-based paths, making them portable. This highlights a path-portability inconsistency between cron job metadata and the executable scripts.

## Facts
- Searched /home/davec/.hermes/cron/jobs.json and /home/davec/.hermes/profiles/systems/cron/jobs.json for hardcoded macOS paths (/Users, /Volumes, /opt/homebrew) and launchctl references
- Job d83aeb5238b5 "Workday start reminder" has .last_failure.detail = /Users/davec/.hermes/hermes-agent/gateway/session_persistence.py
- Job 416d80c0427d "shared-skills-sync" has .last_failure.detail = /Users/davec/.hermes/scripts/sync-shared-skills.sh
- ~/.hermes/scripts/hermes-okf-mirror.sh defines OUT="$HOME/data/okf/hermes/bundle", SCRIPT="$HOME/.hermes/scripts/hermes_conversation_export.py", LOG_DIR="$HOME/data/okf/hermes"
- ~/.hermes/scripts/nightly_okf_index.sh defines LOG="$HOME/data/okf/nightly.log" and invokes consolidate_conversations.py, chatgpt_to_okf.py, abacus_to_okf.py, okf_to_agentmemory.py, am_to_basic_memory.py via $HOME paths
- Command exit code 0, not an error, auto-approved via saved 'always' approval

## Concepts
- cron jobs
- path portability
- shell scripting

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/profiles/systems/cron/jobs.json`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
