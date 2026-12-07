GAZI ELECTRONICS — iPhone vs Android ("আসল রাজা কে?") FINAL PRODUCTION FOLDER
=============================================================================

FOLDER STRUCTURE:
1. srt/
   - 01_lip_sync_speaker_perfect_timestamps.srt
       65 cues locked to the exact millisecond acoustic vocal onset/offset of the master MP3,
       including explicit verified speaker names ([Sojib] / [Neha]) on every cue.
       (Sojib: 35 male cues · Neha: 30 female cues · 0 uncertain cues)
   - 02_original_immutable_with_speakers.srt
       Exact raw timestamps from the original competition SRT (00:00:00,096 --> 00:03:43,680)
       with verified speaker names ([Sojib] / [Neha]) added.
   - 03_lip_sync_clean_subtitles.srt
       Acoustic MP3 lip-sync timestamps with clean broadcast subtitle text (no speaker prefix).
   - 04_lip_sync_manifest_and_sfx.json
       Full 65-cue JSON manifest including word-level lip-sync timings, active/listener mouth lock,
       gestures, emotions, camera directions, and the 31-zone timestamped sound design timeline.

2. svml/
   - episode.svml
       Editable Hypit SVML markup covering all 9 acts and 65 cues.

3. audio/
   - iPhone_vs_Android_master_voiceover.mp3
       Authoritative master voiceover audio file.

4. images/studio/
   - podcast_studio_backdrop.jpg / .png
   - character_sojib_portrait.jpg / .png
   - character_neha_portrait.jpg / .png

5. images/converted_uploads/
   - Any .jfif, .webp, .png, or .jpg reference images uploaded via the Studio's
     "Final Folder & Image Converter" modal are automatically converted via FFmpeg
     into clean .png or .jpg files and stored here (and bundled into the downloadable ZIP).
