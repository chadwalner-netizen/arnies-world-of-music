ARNIE'S WORLD OF MUSIC — MOBILE PLAYLIST PLAYBACK TEST
November 17, 2026

This ZIP contains the complete website, including all existing pages, guitars,
photos, video library content, song corrections, and saved-playlist features.

Changes in this revision:
- On Android and iOS, the embedded YouTube player uses YouTube's built-in video
  queue for continuous playlist playback.
- The visible song title and playlist position follow YouTube's current song.
- If YouTube misses a video-ended event, the player monitors the end of the
  song and attempts to move to the next recording.
- Next and Previous now update the song selection on mobile. If the embedded
  player fails to initialize, the page offers a manual player and YouTube link.
- Updated the instructions under the player to reflect mobile limitations.
- Desktop playback keeps its existing individual-video switching approach.

TEST BEFORE PUBLISHING:
1. Keep the current live website as it is for now.
2. Extract this ZIP into a separate folder (don't open pages inside the ZIP).
3. Open the local playlist in Firefox and Edge for a quick desktop check.
4. When ready for a real Samsung test, host the extracted site through a web
   server, for example GitHub Pages on a test branch or another HTTPS preview.
   Local file:/// links on the phone are not a reliable substitute.
5. On the Samsung phone, save three songs to Playlist 1 (saved lists are local
   to each browser), then play all three without touching the screen. Also
   check Next, Previous, and playback after seeking near the end of a song.

NOTE: YouTube and mobile browsers can prevent unattended autoplay. This fix
improves queue handling and recovery, but no website can override those
browser/YouTube restrictions. Actual Samsung testing is still required.

Files changed from the supplied prototype:
  playlist.js
  playlist.html
  MOBILE_PLAYBACK_FIX_README.txt (new)
