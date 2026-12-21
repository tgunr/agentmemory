---
type: CommandRun
title: Read reminders-kanban plugin README
description: Ran terminal command to view README.md and list docs directory in /home/davec/.hermes/plugins/reminders-kanban
resource: agentmemory://observation/obs_mxu4a3ox_e290ede38552
tags: ["Hermes Desktop plugin", "Apple Reminders Kanban board", "agent task delegation", "plugin installation via Hermes Marketplace", "commandrun"]
timestamp: 2026-12-19T07:50:02.289388+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to read the first 80 lines of the reminders-kanban plugin README and list its docs directory. The README documents a Hermes Desktop plugin that converts Apple Reminders lists into a Kanban board, enabling delegation of reminders to Hermes as an agent, review of results, and acceptance that checks off the original reminder. Installation instructions and feature details were captured for context.

## Facts
- Plugin name: Apple Reminders Kanban
- Plugin path: /home/davec/.hermes/plugins/reminders-kanban
- README describes turning Apple Reminders into a Kanban board in Hermes Desktop
- Requirements: macOS 14+, Hermes Desktop with Hermes 0.23.6+, Xcode Command Line Tools
- Install via: hermes plugins install reminders-kanban --enable
- Git install from: https://github.com/nicolasdmolina/hermes-reminders-kanban-plugin.git branch v0.1.0-beta.8
- Plugin delegates reminders as cards; Hermes picks them up via agent pickup and runs tasks in separate chats
- Accepting a card checks off the original reminder in Apple Reminders and moves card to Done
- Plugin beta.3 used in demo recording with scripted model replies

## Concepts
- Hermes Desktop plugin
- Apple Reminders Kanban board
- agent task delegation
- plugin installation via Hermes Marketplace

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/README.md`

_Importance: 3 · Confidence: 1_
