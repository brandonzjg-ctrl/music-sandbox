# Sheet Music Sandbox

A single-file sheet-music toy: click a staff to drop a note, drag it to change pitch, pick note lengths and accidentals, set the tempo, loop it, and hear it played with WebAudio.

Play online: **https://is.gd/musicsandbox** (mirror: https://brandonzjg-ctrl.github.io/music-sandbox/)

## How to use

- **Click the staff** to add a note; **drag** a note to change its pitch; **right-click** deletes it.
- Choose note length (whole / half / quarter / eighth) and accidentals (♮ ♯ ♭) in the toolbar.
- **▶ Play** plays the score, **Loop** repeats it, **Tempo** (BPM) sets the pace.
- **Undo** steps back, **Demo** loads a short melody, **Clear** empties the staff.
- **Space** plays/pauses the current score. The score and tempo save in `localStorage` (`sms-score-v1`).

`window.__music` exposes debug hooks; page errors are collected in `window.__err`.

Built by Brandon (`brandonzjg-ctrl`).

## Entry gate

The page opens with the same one-time entry gate as the hub (brandonzjg-ctrl.github.io): player
name, birthdate, parent/guardian's Gmail when under 13, the Valley Policies tick, then a 6-digit
seal code shown on the slip. The card lives in `localStorage` `sandbox-hub-card-v1`, shared with the
hub and the other sandboxes on GitHub Pages, so entering on any one of them signs you in everywhere.
`window.__gate.status()` → `'passed' | 'pending'`, `window.__gate.state()`, `window.__gatePass()`.
