---
type: Search
title: PopClip JavaScript axios bundling and network entitlement
description: PopClip Developer docs results for JavaScript actions, bundled axios, and network entitlements
resource: agentmemory://observation/obs_mxuceynz_0fd7201a402a
tags: ["PopClip JavaScript environment", "PopClip JavaScript actions", "bundled NPM modules", "axios 1.12.2", "network entitlement", "XMLHttpRequest", "require and import module resolution", "extension config entitlements", "search"]
timestamp: 2026-12-19T11:37:45.983436+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A web search returned PopClip Developer documentation explaining how JavaScript actions use bundled modules and network access. It states that axios 1.12.2 is bundled and can be imported or required, and that network or XHR use requires the network entitlement in the extension config. This matters for implementing PopClip actions that fetch URLs through axios.

## Facts
- PopClip JavaScript actions and module extensions run inside PopClip's JavaScript environment and can interact with PopClip through the global popclip object.
- PopClip bundles some NPM libraries, including axios version 1.12.2 as an HTTP client; modules can be imported by name, such as import axios from "axios" or const axios = require("axios"), and import statements are converted to require calls.
- JavaScript code can import bundled libraries and other files from the extension package, including JSON that parses to an object.
- To use XHR, the network entitlement must be present in the entitlements array in the extension config; PopClip provides its own XMLHttpRequest implementation and it is the only way for JavaScript code to access the network, while axios is an easier wrapper around XHR.
- A Download Text example defines requirements [url], entitlements [network], and after copy-result, then uses axios.get(popclip.input.data.urls[0]) and returns response.data; axios calls throw an error if the HTTP status is not 200/2xx.
- A Page Title example shows require("axios"), popclip.input.data.urls[0], after show-result, and extracting the page title from the fetched response.

## Concepts
- PopClip JavaScript environment
- PopClip JavaScript actions
- bundled NPM modules
- axios 1.12.2
- network entitlement
- XMLHttpRequest
- require and import module resolution
- extension config entitlements

_Importance: 5 · Confidence: 1_
