---
type: CommandRun
title: Medium sign-in email submission rejected by server
description: browser_exec: set email input, clicked Continue, got "unrecognized email" error
resource: agentmemory://observation/obs_mudza7uv_46ba7ea4d7de
tags: ["Browser automation", "JavaScript DOM manipulation", "Native property setter value binding", "Medium sign-in flow", "Form submission validation", "commandrun"]
timestamp: 2026-09-23T10:46:43.780587+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

Automated browser interaction on Medium's sign-in page: JavaScript found an email input, programmatically set its value to davec@mac.com using the native property setter and dispatched an input event, then clicked the Continue button. After waiting 4 seconds, the page displayed an error stating the email was not recognized, offering alternative sign-in options or account creation. The attempt demonstrates DOM-based form filling but failed server-side validation.

## Facts
- Email input located via document.querySelectorAll('input') filtered by type==='email'
- Value set to davec@mac.com using Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set and input event dispatched with bubbles:true
- Continue button located by innerText trim==='Continue' and clicked after 1 second delay
- Page responded: "Sorry, we didn't recognize that email." with sign-in options and create account link
- Final URL: https://medium.com/m/signin
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe

## Concepts
- Browser automation
- JavaScript DOM manipulation
- Native property setter value binding
- Medium sign-in flow
- Form submission validation

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 5 · Confidence: 1_
