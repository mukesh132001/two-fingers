# ✌️ Two Fingers — Hand DJ Mixer

A two-deck DJ mixer you control with your hands in front of a webcam. Runs fully in the browser
(Chrome / Edge) using Google MediaPipe hand tracking + the Web Audio API. No install, no account,
and no video leaves your computer.

## Run it

**Easiest:** double-click `index.html` → it opens in Chrome → click **Start camera & mixer** → allow the camera.

**If the camera or model won't load** (some browsers block things on `file://`), serve it locally:

```bash
cd two-fingers
python -m http.server 8000
```
Then open <http://localhost:8000>.

Works the same on Windows and Mac.

## Controls

Your **left hand controls Deck 1**, your **right hand controls Deck 2** (whichever side of the screen the hand is on).

| Gesture | Does |
|---|---|
| ✊ Fist | Play / pause that deck |
| 👌 Pinch (thumb + index, other fingers up) | Move up / down → volume |
| ✌️ Two fingers | Slide left / right → crossfader |
| ☝️ Point (index only) | Move up / down → bass (LOW EQ); drop it to kill the bass |
| 🤘 Rock sign | Twist your wrist like a knob → filter (left = low-pass, right = high-pass) |
| 🤙 Pinky out | Toggle an 8-beat loop |
| 👏 Clap (both hands together) | Auto transition with the panel settings; clap again to cancel |
| 🖐️ Open hand | Neutral — let go of a control |

Keyboard / mouse backup: **Q** / **P** play-pause, **← / →** crossfader, **T** transition. Every knob and slider is clickable.

**Music:** *Load MP3* (or drag a file onto a deck), or *Demo beat* (Deck 1 = 120 BPM house, Deck 2 = 124 BPM techy —
different tempos on purpose so you can hear beatmatching work).

### Auto transition (like Spotify's mix editor)

| Setting | Options |
|---|---|
| Length | 4 / 8 / 16 bars |
| Volume | Overlap · Crossfade · Cut at centre |
| EQ | Center bass swap · Gradual bass swap · None |
| Filter | High pass in / out · Low pass in / out · None |
| Looping | 8 beat loop · None |
| Beatmatching | On / off |

The transition goes from the deck the crossfader is on to the other one, and starts on the next beat.

**Tips:** good front lighting, hands about 0.5–1 m from the camera, keep each hand on its own half of the screen.

## How it works

- `HandLandmarker` (MediaPipe Tasks Vision) finds up to 2 hands → 21 landmarks each, ~30 fps.
- Each hand is classified as fist / peace / pinch / open by comparing fingertip vs. knuckle distance from the wrist.
  A gesture must hold for 3 frames before it counts (stops flicker).
- Controls are *relative*: when you start a pinch, the current volume is "grabbed" and your hand movement
  changes it from there — no sudden jumps.
- Audio: `track → LOW/MID/HIGH EQ → high-pass → low-pass → volume → crossfade → limiter`, equal-power crossfade.
- BPM + first beat are detected when a track loads (bass-weighted onset envelope → autocorrelation → beat-grid fit).
  SYNC / beatmatching matches the tempo, then nudges the track so the kicks line up.
- Loops are sample-accurate (Web Audio buffer loop points), snapped to the beat grid.

## Roadmap

- [x] Step 1 — two decks, play/pause, volume, crossfader by hand
- [x] EQ, one-knob filter (wrist twist), 8-beat loop
- [x] BPM detection + beatmatching
- [x] Auto transition (clap) with Spotify-style settings
- [ ] Effects (echo / reverb) on a gesture
- [ ] Waveform display
- [ ] Step 2 — send gestures out as MIDI (Web MIDI → loopMIDI on Windows / IAC on Mac) to control
      rekordbox or djay, which can play Spotify Premium tracks
