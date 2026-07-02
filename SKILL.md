---
name: OpenOats Meeting Notes
description: |
  Set up and use OpenOats — an open-source macOS meeting note-taker with
  offline Whisper transcription and knowledge-base live suggestions.
---

# OpenOats Meeting Notes

Provenance:

- Source repo: https://github.com/yazinsai/OpenGranola
- Discovery URL: https://news.ycombinator.com/item?id=47425646

OpenOats (formerly OpenGranola) is a native Swift macOS app that sits beside
your call, transcribes both sides of the conversation in real time using
on-device Whisper, and searches your own notes to surface relevant talking
points when they matter.

## What This Skill Does

Help the user install, configure, and get the most out of OpenOats for
real-time meeting transcription and knowledge-base-powered live suggestions.

### Core capabilities the skill covers

1. **Installation** — Homebrew tap, DMG download, or build from source.
2. **Provider setup** — Choose between fully local (Ollama) or cloud
   (OpenRouter + Voyage AI) for LLM suggestions and embeddings. Also supports
   any OpenAI-compatible `/v1/embeddings` endpoint.
3. **Knowledge base configuration** — Point the app at a folder of Markdown or
   plain-text notes for contextual retrieval during calls.
4. **Live session workflow** — Start a session, read the real-time transcript,
   review surfaced suggestions, and copy or export the transcript.
5. **Meeting notes generation** — After a session, generate structured notes
   via the built-in template system.
6. **Privacy guidance** — Explain what data stays local vs. what reaches cloud
   providers, and recording consent obligations.
7. **Troubleshooting** — Model download issues, audio permission problems,
   system audio capture setup, Ollama connectivity.

## Inputs

- **User question or goal** (text): what they want to accomplish with OpenOats.
- **Optional attachments**: meeting transcript exports, configuration
  screenshots, knowledge base sample files, error logs.

## Output Contract

Return clear, actionable guidance specific to the user's question. When
providing setup steps, reference the actual OpenOats UI (Settings via Cmd+,)
and concrete config values. When troubleshooting, ask for the relevant context
(macOS version, provider choice, error message) before guessing.

## Key Technical Details

- **Platforms**: Apple Silicon Mac, macOS 15+
- **Transcription**: Fully offline via Apple Speech / local Whisper model
  (~600 MB first-run download)
- **LLM providers**: OpenRouter (cloud) or Ollama (local) for suggestions
- **Embedding providers**: Voyage AI, Ollama, or any OpenAI-compatible endpoint
- **Storage**: Transcripts saved to `~/Documents/OpenOats/` as plain text and
  structured session logs
- **Screen sharing safe**: App window hidden from screen share by default
- **Install methods**:
  ```
  brew tap yazinsai/openoats https://github.com/yazinsai/OpenOats
  brew install --cask yazinsai/openoats/openoats
  ```
  Or download DMG from GitHub Releases, or `./scripts/build_swift_app.sh`.
