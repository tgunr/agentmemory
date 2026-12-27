---
type: Observation
title: PopClip JavaScript action config keys verified
description: Browser documentation check for PopClip JavaScript action configuration and return/error behavior
resource: agentmemory://observation/obs_mxubn8gx_8e13b1892de5
tags: ["PopClip JavaScript actions", "PopClip config header", "javaScriptFile", "popclip global API", "TypeScript support", "observation"]
timestamp: 2026-12-19T11:16:12.321182+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The agent used browser_exec to load PopClip's JavaScript action documentation and verify config keys and execution semantics. The extracted details cover config fields, return handling, error signaling, and common API calls for actions that paste or automate input.

## Facts
- Source page: https://www.popclip.app/dev/js-actions.
- A PopClip JavaScript action runs in PopClip's JavaScript environment with access to selected text and PopClip via the global popclip object.
- Action config uses a // comment header; a code snippet is equivalent to a config snippet whose javaScriptFile is the snippet itself.
- Config supports javaScript as a JavaScript string and javaScriptFile as a path to a .js or .ts file in the package directory.
- The script entry point is top level; PopClip loads the script, wraps it as a function, and calls it when the action runs; .ts files enable TypeScript support.
- Scripts take input from the global popclip object; returning a string passes it to the after step, while non-string returns such as number or object are ignored.
- Success is normal completion with a value or undefined; failure is signaled by throwing an error, which PopClip catches and displays as a shaking X.
- To open settings UI for user settings/sign-in problems, throw an error starting with settings error or not signed in (case insensitive), for example Settings error: missing API key.
- Example header fields include #popclip, name, icon, after, requirements, description, and popclipVersion; an example chains await popclip.pasteText(popclip.input.text) and await popclip.pressKey("return").
- Another example opens a URL with await popclip.openUrl, waits with sleep, copies text to the clipboard, and pastes with a key press as a workaround for apps lacking a query parameter.

## Concepts
- PopClip JavaScript actions
- PopClip config header
- javaScriptFile
- popclip global API
- TypeScript support

_Importance: 3 · Confidence: 1_
