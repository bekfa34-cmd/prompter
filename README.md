# Prompter

Phone teleprompter that films you with the front camera. Big text scrolls at the top of the screen, right under the camera.

## Use it
1. Open the site in Safari, Share → Add to Home Screen.
2. Tap a script. Allow camera + microphone.
3. Tap ● Rec → 3-2-1 → read. Tap the text to pause/resume. Drag the text while paused.
4. ■ Stop → Save video → Save Video (goes to Photos).

## Add a script (for Claude)
Add an object to `scripts.json`: `{"title": "...", "text": "line\nline"}`.
Lines that start with `[` (like `[SHOT] close-up`) show small, as directions. Then commit and push; GitHub Pages updates in about a minute. Bek taps Refresh list.
