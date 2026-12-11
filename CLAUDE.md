# CLAUDE.md

Notes for Claude (and humans) working on this project.

## What this is

A browser recreation of the **Unisonic hockey game**, from Unisonic's 1977 "PONG"-style home console
(reference video: https://youtu.be/zFOkE1_52NA). It started as a single-file HTML5 canvas game
built with Gemini and is hosted on GitHub (`rdprogramer/bigh`).

**Long-term goal:** grow this into a *virtual Unisonic console* on the web. That means a console shell
(power switch, game selector, difficulty/speed switches, reset, on-screen controllers) and the
hockey game as the first "built-in game". Other games are optional and come later, one at a time.

## Files

| Path | Purpose |
|------|---------|
| `index.html` | The **current** playable game. Self-contained: HTML + CSS + JS, no build step, no dependencies. |
| `versions/hockey-vX.Y.html` | Frozen snapshot of each released version. Never edit these. |
| `CHANGELOG.md` | What changed in each version, and why. |
| `large win by 2 - at 9 v2 faster puck paddles.html` | Older Gemini-era variant (slower puck, held-key movement). Kept for reference. |

## Versioning rules (important)

The user wants every version kept. For each change set:

1. Make the change in `index.html` and update the version comment near the top of `<head>`.
2. Copy the finished file to `versions/hockey-vX.Y.html` (minor bump for fixes/features, major bump for
   big changes such as the console shell).
3. Add an entry at the top of `CHANGELOG.md`.
4. Git commit only when the user asks. Suggested message: `vX.Y: <summary>`; a tag `vX.Y` is welcome.

Never overwrite or delete an existing file in `versions/`.

## How to run

Open `index.html` in a browser. No server needed. (If a future version loads separate files, use
`python3 -m http.server` from this folder.)

## Game design (as built)

- Canvas is 1200×900 (4:3, like a CRT), scaled to fit the window with CSS.
- Each player controls **two paddles that move together**: a goalie near their own goal and a forward
  in the opponent's half (left: x=20 and x=750; right: x=1170 and x=450). This mirrors the
  "hockey/soccer" style of the 1970s ball-and-paddle chips.
- Forwards deflect the puck toward the opponent's goal, angled by where it hits the paddle.
  Goalies send the puck straight back.
- Goals are the gaps in the end boards (315 px tall, centered). First to 9, win by 2.
- After a goal there is a 2-second pause, then the player who was scored on serves.
- Sound: square-wave beeps from the Web Audio API (paddle 600 Hz, top/bottom board 500 Hz,
  end board 300 Hz, goal 900 Hz).
- Controls: W/S left player, ↑/↓ right player, G start, P or Esc pause, R replay, Q quit.

## Code conventions

- Keep it one self-contained HTML file for as long as possible (easy to share, easy to host on
  GitHub Pages).
- Plain JavaScript, no frameworks, no build tools.
- The simulation runs at a **fixed 60 steps per second** (`update()`), and drawing happens on every
  `requestAnimationFrame` with interpolation between steps. Put game rules in `update()`, never in
  drawing code. Timers (such as the serve delay) count ticks, not `setTimeout`, so pause freezes them.
- Read input from the `heldKeys` set (lower-case key names), not from individual key events.
- Tuning constants live at the top of the script under `// ---- Tuning`.

## Testing

No test suite yet. For logic checks, the script can be run headlessly in Node with stubbed
`document`/`canvas`/`AudioContext` objects and a fake `requestAnimationFrame` clock. Always also
play it in a real browser: feel matters more than numbers in this project.

## Console project: open questions

- Exact console model and chip (the video title says "Unisonic PONG Console from 1977"). The model
  number decides which built-in games, switches and sounds the virtual console should have.
- Were the originals black-and-white only? Did paddle size / puck speed switches exist?
- Controller style: dials (rotary paddles) vs. joysticks. Dials could map to mouse or touch drag.
