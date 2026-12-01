---
name: video-player
description: Play a requested video, movie, or trailer in mpv. Searches local video files by title first, then YouTube if no local match is found.
---

When the user asks to play/watch a named video, run the helper with their title/query as plain arguments:

`pwsh -NoProfile -File 'C:\Users\ASUS\Documents\PowerShell\play_video.ps1' <title or search words>`

The helper only opens supported video files (`.mkv`, `.mp4`, `.avi`, `.mov`, `.wmv`, `.m4v`, `.webm`, `.mpg`, `.mpeg`) or explicit HTTP(S) URLs. It refuses subtitle paths and other non-video files. For title queries it searches recursively in `D:\User\ASUS\Videos`, the user's `Videos`, and `Downloads`, matching title tokens against video filename/folder tokens and requiring an exact SxxExx match for season/episode requests. If there is no local video match, it fails clearly and opens nothing; do not silently substitute YouTube. Online playback requires the user to explicitly provide a URL or ask for online search.

Do not manually substitute a YouTube search for a title request; always run the helper so local copies are checked first. Do not claim success unless the helper reports that mpv was launched. If it reports a YouTube target, say it did not find a local match.
