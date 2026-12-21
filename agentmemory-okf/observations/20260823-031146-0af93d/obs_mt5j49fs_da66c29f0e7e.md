---
type: Error
title: Browser exec failed: missing browser-use plugin
description: Attempted to load Hermes Desktop docs to verify unread-sessions behavior, but browser configuration prevented page fetch.
resource: agentmemory://observation/obs_mt5j49fs_da66c29f0e7e
tags: ["browser automation", "browser-use plugin configuration", "Hermes tools", "web page text extraction", "tool configuration error", "error"]
timestamp: 2026-08-23T08:12:20.293518+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 2
confidence: 1
---
# Summary

A browser_exec call was made to fetch the official Hermes Desktop docs page for verifying unread-sessions behavior. It failed immediately because the Hermes browser configuration points to an unregistered 'browser-use' plugin. No page content was returned, so the documentation check remains incomplete.

## Facts
- browser_exec was used to load https://hermes-agent.nousresearch.com/docs/user-guide/desktop to confirm unread-sessions behavior.
- The script used browser_use-style Agent, goto_url, wait_for_load, page_info, and JavaScript document.body.innerText to print title, URL, and up to the first 6000 characters of page text.
- Execution failed with ValueError: browser is configured to use 'browser-use' via hermes tools, but no registered browser plugin has that name.
- The error advises installing the corresponding browser plugin or fixing the config key spelling, and running 'hermes tools' to change it.
- No page content or documentation details were retrieved because the browser tool failed before loading the page.

## Concepts
- browser automation
- browser-use plugin configuration
- Hermes tools
- web page text extraction
- tool configuration error

_Importance: 2 · Confidence: 1_
