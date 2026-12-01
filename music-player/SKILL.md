---
name: music-player
description: Play, pause, skip, stop and set volume for music on this PC. Use when the user asks to play a song, mood or genre, or control playback.
---

Run in PowerShell: `pwsh -NoProfile -File 'C:\Users\ASUS\Documents\PowerShell\mc.ps1' <cmd> [args]`

- play <search words>: replaces the current track with the top YouTube result. Turn moods into a query, e.g. "soothing" → `play soothing piano music`
- pause: toggles pause/resume
- next: next track
- vol <0-100>: set volume
- stop: quit the player

Rules:
- Any new song request uses `play`.
- Playback runs in the background; don't wait for output.
- Confirm in one short line what was played.
