---
type: discovery
title: Located Document/application static getters and Collection iterator in Affinity SDK
description: Explored /tmp/affinity-sdk source to find static get current/documents and Symbol.iterator definitions
resource: agentmemory://observation/obs_mujvovd4_111883666d8b
tags: ["static getter", "Document API", "Collection class", "Symbol.iterator", "Affinity SDK", "discovery"]
timestamp: 2026-09-27T13:52:46.019035+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Ran grep/sed commands in /tmp/affinity-sdk to locate static getter methods and the Collection iterable pattern. Found static get current() in document.js and application.js, static get documents() in application.js, a Symbol.iterator generator in handleobject.js, and the Collection class in collection.js. The sed extraction failed due to shell quoting, but grep results provided the needed locations.

## Facts
- document.js:326 defines static get current() calling DocumentApi.getCurrent(), checking DocumentApi.isOpen(res), wrapping result in new Document(res), else null
- application.js:51 defines static get current(); application.js:97 defines static get documents()
- handleobject.js:107 defines Object.defineProperty(view, Symbol.iterator, {value: function* () {...}})
- collection.js:34 declares class Collection {}
- The sed range command failed with invalid command code ",+8p" due to command substitution quoting

## Concepts
- static getter
- Document API
- Collection class
- Symbol.iterator
- Affinity SDK

## Files
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/application.js`
- `/tmp/affinity-sdk/handleobject.js`
- `/tmp/affinity-sdk/collection.js`

_Importance: 4 · Confidence: 1_
