# Audio Generation Script

## Script
- `generate_chunking_audio.py` — Generates MP3 immersion audio and sidecar `.json` timeline files (`{text, start, end}`) via `edge-tts` and `ffprobe`/`ffmpeg`.
- For Chunking (`24_Chunking_語塊與聽力自動化`), it also wraps matching sentences with `[sentence](#audio-time=MM:SS)` links (idempotent) for the **Audio Timestamp Player** Obsidian plugin.
- Keep `.obsidian/scripts/generate_chunking_audio.py` and `HML_Wiki/.obsidian/scripts/generate_chunking_audio.py` in sync.

## Requirements
- Python venv with `edge-tts`: `/home/siriush/Code/py_venv/.venv/bin/python`
- `ffmpeg` and `ffprobe` in `PATH`
- Obsidian plugin **Audio Timestamp Player** enabled (for clickable `#audio-time=` links)

## Usage
Run from `/home/siriush/Code/Note` (`--vault-root .`, because the script prepends `HML_Wiki/`):

```bash
PY=/home/siriush/Code/py_venv/.venv/bin/python
SCRIPT=.obsidian/scripts/generate_chunking_audio.py

# Generate missing audio for both Chunking (24) and Vocabulary (23)
$PY $SCRIPT --target all --vault-root .

# Regenerate a single day (creates .json timeline + updates #audio-time= links for Chunking)
$PY $SCRIPT --target 24 --day 34 --force --vault-root .

# Re-apply callouts and Chunking #audio-time= links without regenerating existing MP3s
$PY $SCRIPT --target 24 --day 34 --vault-root .

# Normalize audio callouts only
$PY $SCRIPT --update-titles-only --vault-root .
```

## Options
- `--target {all,chunking,vocab,24,23}` (default: `all`)
- `--day N` — Limit to a specific day number
- `--force` — Overwrite existing MP3 and `.json` files
- `--update-titles-only` — Only normalize audio callouts
- `--voice NAME` (default: `ja-JP-NanamiNeural`)
- `--vault-root PATH` (default: `.`)

## Notes
- Existing MP3s without a `.json` sidecar need `--force` once to generate timestamps and links.
- Vocabulary (`23`) outputs `.json` sidecars, but does not yet inject `#audio-time=` links into Markdown.
- `Audio Timestamp Player` supports integer seconds (`MM:SS` / `HH:MM:SS`) and seeks to the start time; it does not auto-pause at sentence end.
