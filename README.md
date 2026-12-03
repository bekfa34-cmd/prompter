# Prompter

Phone teleprompter that films you with the front camera. Big text scrolls at the top of the screen, right under the camera.

## Use it
1. Open the site in Safari, Share → Add to Home Screen.
2. Tap a script. Allow camera + microphone.
3. Tap ● Rec → 3-2-1 → read. Tap the text to pause/resume. Drag the text while paused.
4. ■ Stop → Save video → Save Video (goes to Photos).

## High quality: computer + iPhone back camera
- **Through the computer:** on a Mac, open the site in Safari or Chrome, put the iPhone on a stand near the Mac (screen locked, Wi-Fi + Bluetooth on, same Apple ID). In the camera menu pick the iPhone camera (Continuity Camera = back camera). Rec saves on the Mac.
- **Best quality (4K):** pick **Text only** on the computer, film with the iPhone Camera app (back camera, 4K) placed right under the screen. Rec just starts the scroll.
- Space bar pauses/resumes the scroll.

## Add a script (for Claude)
Add an object to `scripts.json`: `{"title": "...", "text": "line\nline"}`.
Lines that start with `[` (like `[SHOT] close-up`) show small, as directions. Then commit and push; GitHub Pages updates in about a minute. Bek taps Refresh list.
