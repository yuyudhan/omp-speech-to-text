# omp-speech-to-text

Speech-to-text extension for [oh-my-pi (omp)](https://github.com/can1357/oh-my-pi) —
push-to-talk dictation via sox + Groq Whisper.

## Features

- **Push-to-talk** recording via sox (Ctrl+' shortcut)
- **Groq Whisper** transcription (also supports OpenAI and custom endpoints)
- **LLM cleanup** pass — fixes punctuation, capitalization, and coding
  homophones (pie→pi, Jason→JSON, cash→cache, etc.)
- **Multiple languages** — auto-detect or pick from English, Hindi, Spanish,
  French, German, Japanese, Chinese
- **Microphone picker** — select from available macOS audio inputs
- **Persistent preferences** — provider, model, mic, and language choices
  survive across sessions

## Prerequisites

- **sox** — `brew install sox`
- **GROQ_API_KEY** — get one at [console.groq.com](https://console.groq.com)

## Install

```bash
omp plugin link /Users/ankur/code/pankajudhas81/omp-speech-to-text
```

Once published to npm:

```bash
omp plugin install @pankajudhas81/omp-speech-to-text
```

## WezTerm key mapping (required for Ctrl+')

WezTerm emits no CSI-u sequence for Ctrl+symbol without an explicit binding
(in legacy mode Ctrl is ignored for `'`, so the keystroke just types an
apostrophe). Add this entry to `wezterm/wezterm.lua` inside `config.keys`:

```lua
-- Ctrl+' → CSI-u (\x1b[39;5u) so omp receives the chord for voice toggle.
-- tmux forwards CSI-u unmodified (extended-keys always + extkeys advertised).
{ key = "'", mods = "CTRL", action = wezterm.action.SendString("\x1b[39;5u") },
```

No tmux change is needed — `extended-keys always` and `extended-keys-format csi-u`
are already set in the tmux config.

## Commands

| Command           | Description                   |
| ----------------- | ----------------------------- |
| `/voice`          | Toggle recording (start/stop) |
| `/voice-cancel`   | Cancel the current recording  |
| `/voice-provider` | Switch transcription provider |
| `/voice-model`    | Pick Whisper model            |
| `/voice-mic`      | Pick audio input device       |
| `/voice-language` | Set language or auto-detect   |

## Shortcut

**Ctrl+'** — toggle voice recording (same as `/voice`)

## Providers

| Provider | API Key Env      | Default Model    |
| -------- | ---------------- | ---------------- |
| Groq     | `GROQ_API_KEY`   | whisper-large-v3 |
| OpenAI   | `OPENAI_API_KEY` | whisper-1        |
| Custom   | (configurable)   | whisper-large-v3 |

## How It Works

1. Press Ctrl+' (or run `/voice`) to start recording
2. Speak your prompt
3. Press Ctrl+' again to stop
4. Audio is sent to the configured Whisper API
5. Transcription is cleaned up by an LLM (Groq Llama 3.3 70B)
6. Cleaned text is pasted into the omp editor

## Development

```bash
bun install
bun run check   # type-check
bun run build   # compile to dist/
```

## License

MIT
