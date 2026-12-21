---
type: Search
title: Tool search found process kill/restart options
description: Searched process signal/restart terms; found ComfyUI stop, terminal tab close, and process_manage.
resource: agentmemory://observation/obs_mx8zdtrh_208c144e6664
tags: ["tool_search", "process management", "process termination", "ComfyUI lifecycle", "terminal background processes", "close_terminal vs process_manage kill", "MCP tools", "search"]
timestamp: 2026-12-04T12:49:48.269878+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

A tool search for process kill/restart terms returned three relevant controls: a ComfyUI-specific stop tool, a terminal tab close tool, and generic process management. The key distinction is that close_terminal only hides a terminal tab while process_manage kill terminates the background process. This matters when restarting or stopping processes so the correct action is chosen without assuming tab closure stopped the process.

## Facts
- tool_search queries were "process signal kill restart" and "process_manage kill signal"; total_available was 3368.
- Both queries matched mcp__comfyui__stop_comfyui, close_terminal, and process_manage.
- mcp__comfyui__stop_comfyui is an MCP tool from mcp-comfyui that stops the running ComfyUI process, captures process info for restart with start_comfyui, kills the process tree, and resets the WebSocket client; it requires no arguments.
- close_terminal is a desktop_ui plugin tool that hides a background process's desktop terminal tab only; the process keeps running, output keeps buffering, and the user can reopen the tab from the status stack.
- close_terminal requires process_id and does NOT kill the process; to actually stop it, use process(action='kill').
- process_manage is a terminal plugin tool for polling, waiting, sending input to, or killing terminal(background=true) processes; it requires action.
- process_manage supports poll for status and new output, log for full paged output, wait until exit or timeout with partial output on timeout, submit to append Enter and answer prompts, write to send raw bytes without a newline, close to send EOF stdin, and kill to terminate; completed results remain retrievable by session_id when resuming the owning conversation for up to 7 days, newest 64 results per profile with a rolling output tail.
- process_manage also advertises a handoff action, but the returned description was truncated.

## Concepts
- tool_search
- process management
- process termination
- ComfyUI lifecycle
- terminal background processes
- close_terminal vs process_manage kill
- MCP tools

_Importance: 4 · Confidence: 1_
