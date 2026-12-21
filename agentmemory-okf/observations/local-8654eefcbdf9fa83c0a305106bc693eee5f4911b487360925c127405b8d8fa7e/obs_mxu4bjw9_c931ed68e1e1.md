---
type: FileRead
title: Read reminders-kanban installation docs
description: Reading docs/installation.md from the reminders-kanban plugin repository
resource: agentmemory://observation/obs_mxu4bjw9_c931ed68e1e1
tags: ["Hermes plugin installation", "macOS native helper", "Swift code signing", "Reminders integration", "approvals.single_query_mode", "delegation", "Xcode command-line tools", "plugin.yaml manifest", "fileread"]
timestamp: 2026-12-19T07:51:09.945004+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

Read the reminders-kanban plugin installation documentation covering prerequisites, catalog and GitHub-release install commands, approvals.single_query_mode delegation behavior, and native Swift helper setup with code signing and macOS permissions. The docs warn that clean-account first setup and permission persistence after helper rebuilds require real-device verification beyond successful compiles or existing grants.

## Facts
- Prerequisites: macOS 14 or later with Hermes Desktop and Xcode command-line tools (run xcode-select --install if swiftc is unavailable), and Hermes 0.23.6 or later; older Hermes refuses to load the plugin.
- Delegation needs a running Hermes gateway; each delegated task is one ordinary Hermes chat titled after the reminder, shown in Hermes Recents, with replies, change requests and retries continuing that chat; new chats use the pickup model and reasoning settings or profile defaults.
- Delegated turns run under approvals.single_query_mode (default: approval-gated commands refused, as for scheduled jobs); with approvals enabled the board pauses delegation if one-off turns may run flagged commands and scheduled jobs may not, requiring approvals.single_query_mode=deny in that profile and a retry.
- Release repo has source at root and built package under plugin/; Hermes must load the package directory containing plugin.yaml, desktop/plugin.js and dashboard/plugin_api.py, not the dev root which contains pyproject.toml for source tests.
- Install from the Hermes plugin catalog, which pins the reviewed commit: hermes plugins install reminders-kanban --enable, then hermes plugins doctor reminders-kanban.
- Specific GitHub release install form: hermes plugins install 'nicolasdmolina/hermes-reminders-kanban-plugin#plugin' --ref <full-release-commit-sha> --enable --yes-deps, then hermes plugins doctor reminders-kanban; substitute the published release's full 40-character commit SHA.
- Enable the Desktop half in Capabilities > Plugins; rescan if the Desktop bundle has not appeared.
- Native helper setup: open the Reminders board and click "Set up Reminders access"; the beta checks Apple developer tools, provisions a new per-user code-signing identity when needed, and builds the Swift helper on the Mac using user-domain trust; setup does not change system trust or Gatekeeper, and the signing private key stays on the Mac.
- If developer tools are missing, click "Install Apple tools" and complete Apple's installer, then return and click "Check again"; approve macOS Keychain consent when requested.
- Approve the macOS Reminders prompt when the helper requests access; if access was denied, allow "RK Reminders Helper" in System Settings > Privacy & Security > Reminders, then click "Check again"; a locked Mac can prevent the helper from completing an access request, so unlock the Mac before retrying.
- Select your lists and review their reminders before enabling pickup.
- First setup on a clean account and permission persistence after a helper rebuild require real-device verification; a successful compile or an existing account's permission grant does not establish those checks.
- Keep the owning Hermes gateway running for background work; closing the board does not stop the gateway; work runs as turns in each task's Hermes chat.

## Concepts
- Hermes plugin installation
- macOS native helper
- Swift code signing
- Reminders integration
- approvals.single_query_mode
- delegation
- Xcode command-line tools
- plugin.yaml manifest

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/docs/installation.md`

_Importance: 2 · Confidence: 1_
