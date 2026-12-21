---
type: FileRead
title: Read Hermes profile config display, voice, memory, delegation, skills settings
description: Lines 375+ of /Users/davec/.hermes/profiles/systems/config.yaml, truncated near skills.disabled
resource: agentmemory://observation/obs_mucx736q_4b62a55e8c00
tags: ["Hermes configuration", "TTS/STT voice settings", "memory and delegation settings", "skills configuration", "YAML profile", "fileread"]
timestamp: 2026-09-22T17:00:32.351740+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

Reading the Hermes system profile exposed configuration for CLI display, TTS/STT and voice behavior, memory, delegation, and skills. The settings show local STT, edge TTS default, builtin memory, orchestration enabled, and no automatic subagent approval. The file content was truncated after the start of skills.disabled, so the remaining disabled skill names are unknown.

## Facts
- Requested offset 375 with limit 250; visible output ends mid-list after skills.disabled entries airtable, claude-code, codex, and minecraf due to truncation.
- UI/display settings include bell_on_complete false, show_reasoning false, memory_notifications on, streaming true, timestamps false, final_response_markdown strip, persistent_output true with max 200 lines, persist_prompts true, inline_diffs true, file_mutation_verifier true, credits_notices true, turn_completion_explainer true, show_cost false, skin default, language en, tui_status_indicator kaomoji, cli_refresh_interval 1, interim_assistant_messages true, tool_progress_command false, tool_preview_length 0, tool_progress_grouping accumulate, ephemeral_system_ttl 0, and tool_progress all.
- Platforms set telegram streaming true and discord streaming false; runtime_footer disabled, background_process_notifications concise, and cleanup_progress false.
- Dashboard theme default with show_token_analytics false; OAuth and basic auth fields are empty; privacy redact_pii false.
- TTS provider is edge with voice en-US-AriaNeural; elevenlabs uses voice_id pNInz6obpgDQGcFmaJgB and model eleven_multilingual_v2; openai uses gpt-4o-mini-tts with voice alloy; gemini uses gemini-2.5-flash-preview-tts with voice Kore and audio_tags false; xai uses voice eve, language en, sample_rate 24000, bit_rate 128000; mistral uses voxtral-mini-tts-2603 with voice_id c69964a6-ab8b-4f8a-9465-ec0925096ec8; neutts uses model neuphonic/neutts-air-q4-gguf on cpu with empty ref_audio/ref_text; piper uses en_US-lessac-medium; use_gateway false.
- STT is enabled with provider local, local model base and empty language; openai uses whisper-1; mistral uses voxtral-mini-latest; elevenlabs uses scribe_v2 with empty language_code, tag_audio_events false, and diarize false.
- Voice settings use record_key ctrl+b, max_recording_seconds 120, auto_tts false, beep_enabled true, silence_threshold 200, and silence_duration 3; human_delay mode is off with min_ms 800 and max_ms 2500.
- Context engine is compressor; memory is enabled with user_profile_enabled true, write_approval false, memory_char_limit 2200, user_char_limit 1375, provider builtin, flush_min_turns 6, and nudge_interval 10.
- Delegation has empty model/provider/base_url/api_key/api_mode/reasoning_effort, inherit_mcp_toolsets true, max_iterations 250, child_timeout_seconds 600, max_concurrent_children 10, max_spawn_depth 1, orchestrator_enabled true, and subagent_auto_approve false.
- Skills external_dirs includes /Users/davec/sources/hermes-knowledge/skills; template_vars true, inline_shell false, inline_shell_timeout 10, guard_agent_created false, write_approval false, and creation_nudge_interval 15; disabled list is only partially visible.

## Concepts
- Hermes configuration
- TTS/STT voice settings
- memory and delegation settings
- skills configuration
- YAML profile

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
