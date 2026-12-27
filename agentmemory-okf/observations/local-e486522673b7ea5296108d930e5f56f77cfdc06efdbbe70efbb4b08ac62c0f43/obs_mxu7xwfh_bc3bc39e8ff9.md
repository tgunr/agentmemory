---
type: CommandRun
title: Inspected Hermes cron create delivery options and gateway config
description: Checked CLI help for --deliver and the gateway section in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxu7xwfh_bc3bc39e8ff9
tags: ["Hermes cron scheduling", "cron delivery targets", "failure notifications", "missed-run catch-up", "gateway configuration", "commandrun"]
timestamp: 2026-12-19T09:32:31.469970+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A terminal command inspected `hermes cron create --help` and the gateway section of ~/.hermes/config.yaml to determine cron delivery targets and channel configuration. The help documented multiple delivery grammars plus failure, catch-up, and wrapping behaviors, while the config snippet exposed gateway settings but no concrete channel list. This matters for configuring scheduled jobs with correct delivery and failure routing.

## Facts
- The terminal command completed successfully with exit_code 0 and status ok.
- `hermes cron create --help` shows --deliver accepts origin, local, telegram, discord, signal, platform:chat_id, bot-chat[:profile], or room:<room_id>[@profile]; bot-chat injects output into a local profile's canonical Bot Chat, and room posts into a Group Chat waking only mentioned Bots.
- --failure-deliver uses the same grammar as --deliver; local suppresses failure notices entirely while run state stays visible in `hermes cron list`; omitting it means failures follow --deliver.
- --catch-up {on,off} controls missed runs while the machine was off: on runs once on return and off skips them; missed events are booked as 'missed' rows in `hermes cron runs`; recurring jobs default to cron.catch_up_missed and one-shots skip.
- --wrap-response wraps job output in cron header/footer and overrides global cron.wrap_response; --no-wrap-response delivers output raw; --skill is repeatable for attaching skills.
- The config snippet from /home/davec/.hermes/config.yaml showed gateway settings including media_delivery_allow_dirs: [], message_timestamps.enabled: false, multiplex_profiles: true, strict: false, trust_recent_files: true, trust_recent_files_seconds: 600, and service_install_choice: install.
- The captured output did not list concrete configured channels; it also showed adjacent keys such as goals.max_turns: 20, group_sessions_per_user: true, hooks_auto_accept: false, human_delay settings, image_gen provider fal, and a kanban section.

## Concepts
- Hermes cron scheduling
- cron delivery targets
- failure notifications
- missed-run catch-up
- gateway configuration

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
