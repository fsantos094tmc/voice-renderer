# Voice Renderer

Render plain-text files to MP3 using Microsoft Edge's free neural text-to-speech voices. No API key. No subscription. No telemetry.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)]()

---

## Quick Start

```bash
# Install the only dependency
pip install edge-tts

# Render every .txt in the current directory to .mp3
python voice_renderer.py

# Render a specific folder
python voice_renderer.py /path/to/my-texts

# Custom voice
python voice_renderer.py /path/to/my-texts --voice en-US-GuyNeural

# List all available voices
python voice_renderer.py --list-voices
```

## What It Does

For every `*.txt` file in the input directory, the tool produces a `*.mp3` of the same name. By default it uses **`en-US-AriaNeural`** (warm, professional female voice), but Edge TTS exposes hundreds of voices in dozens of languages.

| Voice | Description |
|---|---|
| `en-US-AriaNeural` | Default. Warm, conversational female. |
| `en-US-GuyNeural` | Confident male. |
| `en-US-JennyNeural` | Friendly female narrator. |
| `en-CA-ClaraNeural` | Canadian female. |
| `en-GB-SoniaNeural` | British female. |

Run `--list-voices` to see the full list.

## Header Stripping

The tool supports an optional metadata header convention. If a `.txt` file contains a `=====...` separator line, everything above it is treated as document metadata and only the content below is spoken.

Example file:

```
MY MEMO TITLE
Voice: en-US-AriaNeural
Date: 2026-05-06

=========================================================

In 2026, every small business in this country has the same problem...
[the actual spoken content goes here]
```

To disable this and render the entire file verbatim, pass `--no-strip-header`.

## CLI Reference

```text
usage: voice_renderer.py [-h] [-o OUTPUT_DIR] [-v VOICE] [--force]
                         [--no-strip-header] [--list-voices]
                         [input_dir]

positional arguments:
  input_dir             Directory containing .txt files (default: .)

options:
  -o, --output-dir      Output directory for .mp3 files (default: same as input)
  -v, --voice           Edge TTS voice (default: en-US-AriaNeural)
  --force               Re-render files even if .mp3 already exists
  --no-strip-header     Render the entire .txt file verbatim
  --list-voices         List all available Edge TTS voices and exit
```

## Behaviour

- **Idempotent** — files where `.mp3` already exists are skipped by default. Use `--force` to re-render.
- **No API key required** — Edge TTS is free and works without authentication.
- **No telemetry** — the script does not phone home or log usage.
- **Internet required** — Edge TTS streams audio from Microsoft's CDN during rendering.

## Use Cases

- Convert long-form memos, reports, or transcripts to audio for commute listening
- Build a personal voice archive of your writing
- Generate MP3 briefings from structured text documents
- Hands-free review of documents while doing other tasks

## License

MIT — see [LICENSE](LICENSE).
