# Agent Guidelines — omp-speech-to-text

## Overview

Speech-to-text extension for oh-my-pi (omp) — push-to-talk dictation via sox +
Groq Whisper. Loaded as an omp plugin via `omp plugin link` (local) or
`omp plugin install` (npm). Not published to npm yet.

## Rules

- 4-space indentation, 80-char line width
- No secrets (API keys, tokens) in any file
- Format before commit: `bun run format`
- Lint before commit: `bun run lint`
- Build must pass: `bun run build`
- No tiny single-expression/single-return functions (inline them)
- Use `Promise.withResolvers()` instead of `new Promise(resolve => ...)`
- Use named types (`VoiceConfig`) instead of `ReturnType<typeof fn>`

## Architecture

6 source files in `src/`:

| File             | Purpose                                          |
| ---------------- | ------------------------------------------------ |
| `index.ts`       | Extension entry — registers shortcut, commands,  |
|                  | and the recording pipeline                       |
| `config.ts`      | Provider registry + persisted preferences        |
| `recorder.ts`    | sox recording state machine                      |
| `transcribe.ts`  | Whisper API client (OpenAI-compatible)           |
| `cleanup.ts`     | Stage-2 LLM cleanup pass                        |
| `prompts.ts`     | System prompt for the cleanup LLM               |

## Key Decisions

- **omp SDK as peer dep** — import type from `@earendil-works/pi-coding-agent`;
  omp's loader remaps `@earendil-works/*` specifiers to its bundled copy at
  load time. The import is type-only and erased at runtime regardless.
- **omp.extensions manifest** — `package.json` uses `"omp"` key (preferred over
  legacy `"pi"` key) pointing at `./src/index.ts`; omp loads TS source
  directly via Bun without a build step.
- **No npm dependencies** — `typebox` (vestigial in the pi fork) is dropped;
  all source files use only `node:*` builtins + global `fetch`.
- **Prefs dir** — `~/.omp/agent/state/voice/prefs.json` (respects
  `PI_CODING_AGENT_DIR` env var override).
- **WAV file** — `/tmp/omp-voice-recording.wav` (distinct from pi's
  `/tmp/pi-voice-recording.wav` to avoid collision if both run).

## Git Commits

Format: `<emoji> <imperative-verb> <description>`
Single line, under 72 chars, no body.
