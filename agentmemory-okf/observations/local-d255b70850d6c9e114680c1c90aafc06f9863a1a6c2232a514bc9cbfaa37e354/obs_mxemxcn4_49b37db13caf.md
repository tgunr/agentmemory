---
type: file_edit
title: Patched voipms-sms skill with SMS API operational rules
description: skill_manage patch applied to the VoIP.ms SMS skill
resource: agentmemory://observation/obs_mxemxcn4_49b37db13caf
tags: ["VoIP.ms SMS API", "REST API query parameters", "Python urllib User-Agent", "DID SMS availability", "skill patch lint", "file_edit"]
timestamp: 2026-12-08T11:47:41.248588+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 6
confidence: 1
---
# Summary

The agent patched the voipms-sms skill to document credentials, API endpoint usage, and common VoIP.ms SMS API pitfalls. The write succeeded but flagged a missing referenced file that should be created or removed for skill standards compliance.

## Facts
- skill_manage patch for skill voipms-sms succeeded with operations_applied 1.
- The patch replaced the credentials section with instructions to set VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD environment variables, recommending a dedicated SMS-only VoIP.ms sub-account and setting them per command because they are not exported in the shell.
- It documented the REST endpoint https://voip.ms/api/v1/rest.php using api_username, api_password, method, and content_type=json parameters, with method details expected in references/voipms-api.md.
- Operational notes added: Python urllib default User-Agent causes HTTP 403 so set a Mozilla User-Agent; bad credentials return HTTP 200 with JSON status invalid_credentials so inspect the JSON status; getDIDsInfo separates sms_available, sms_enabled, and mms_available so answer whether a number can text from sms_enabled; setSMS is a real side effect requiring confirmation while reads do not; verify DIDs by last 7 digits.
- The patch produced a lint warning: body references references/voipms-api.md but that file does not exist in the skill directory; this is an advisory dangling-reference finding, not a blocker, and can be fixed with another skill_manage patch.

## Concepts
- VoIP.ms SMS API
- REST API query parameters
- Python urllib User-Agent
- DID SMS availability
- skill patch lint

_Importance: 6 · Confidence: 1_
