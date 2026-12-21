---
type: CommandRun
title: Failed to open Hermes MoA docs via browser_exec
description: Browser Use mode lacks CDP endpoint; built-in browser tools required
resource: agentmemory://observation/obs_mtk40mm7_ef6d4da099bc
tags: ["browser automation", "CDP endpoint", "BrowserUseBrowserProvider", "Hermes MoA docs", "commandrun"]
timestamp: 2026-09-02T13:06:09.148595+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

An attempt to open the Hermes Mixture of Agents documentation page using browser_exec failed because the cloud browser provider did not expose a CDP endpoint. The error instructs to switch to built-in browser tools instead. No page content was retrieved.

## Facts
- Tool called: browser_exec with code to open https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents
- Error: Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint, so Browser Use mode cannot drive it
- Suggested fix: Switch to the built-in browser tools for this provider
- Code attempted: new_tab, wait_for_load, print page_info url/title/text

## Concepts
- browser automation
- CDP endpoint
- BrowserUseBrowserProvider
- Hermes MoA docs

_Importance: 3 · Confidence: 1_
