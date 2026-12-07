# Code2Video — iPhone vs Android

**Project:** iPhone vs Android — আসল রাজা কে?  
**Brand:** Gazi Electronics  
**Purpose:** Reference-driven, audio-synchronized motion graphics video editing using Code-to-Video.

Repository: https://github.com/sxroot/code2video

Clone or download the entire repository into the active workspace. Preserve its existing structure and file names. The production instructions are in [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md); use them instead of the legacy `README.txt`.

## Production inputs

| Path | Purpose |
|---|---|
| `iPhone_vs_Android_master_voiceover.mp3` | Original voiceover and master duration |
| `01_lip_sync_speaker_perfect_timestamps.srt` | Speaker and cue timing reference |
| `02_original_immutable_with_speakers.srt` | Immutable source dialogue and timing |
| `03_lip_sync_clean_subtitles.srt` | On-screen subtitle source |
| `04_lip_sync_manifest_and_sfx.json` | Timing, speaker and SFX guidance |
| `episode.svml` | Supplemental episode reference |
| `References/Video/` | Editing, motion graphics, SFX and subtitle animation references |
| `References/Images/` | Optional background and visual composition references |
| `References/ref[text, bg] Color Palette.jpeg` | Primary color direction for text and backgrounds |
| `assets/` | Supplied Bangla fonts and English font configuration |

## Deliverable

A continuous edited video, matching the full duration of the original MP3, with animated Bengali subtitles, narration-driven 2D motion graphics, relevant overlays, smooth UI transitions and synchronized sound effects. Target 1920×1080, 16:9, 30 FPS where supported.

This is a video production workspace, not a podcast studio, 3D character project, website or video editing application. Use the existing files; do not create unnecessary resource folders.
