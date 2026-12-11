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
| `index.html` | The **current** virtual console and game. Self-contained: HTML + CSS + JS, no build step, no dependencies, no image files. |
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

## Game design (as built, v2.1)

- **Two views**, switched by `showView()`:
  - *Console view* (first screen): a drawing of the Tournament 1000 built in HTML/CSS (no image
    files), laid out at a fixed design size and scaled to fit by `fitStage()`. Under it are the
    hint line and the START / RESUME buttons.
  - *Game view*: the TV fills the window (1200×900 canvas, 4:3) with CSS scanlines,
    curved-glass shading and a soft phosphor glow, plus a bar with PAUSE and MENU.
- MENU pauses and shows the console; RESUME returns with a 1-second "GET READY" (`holdTicks`).
  Changing the game or Power, or pressing Reset, ends the paused game (`endGame()`).
- v2.0 (TV and console on one screen) is kept in `versions/` as a reference design only.
- Each player controls **two paddles that move together**: a goalie near their own goal and a forward
  in the opponent's half (left: x=20 and x=750; right: x=1170 and x=450). This mirrors the
  hockey/soccer game of the AY-3-8500 style chips.
- Forwards deflect the puck toward the opponent's goal; goalies send it straight back.
- Goals are the gaps in the end boards (315 px tall, centered). **First to 15 wins.**
- After a goal there is a 2-second pause, then the player who was scored on serves
  (automatically, or when Serve is pressed if the Serve switch is on Manual).
- Switches: Size (paddle 60 / 100 px), Speed (puck 12 / 8 px per tick), Angle (Pro: 4 bounce
  angles, Am: 2), Power, Serve Auto/Manual, Reset button, Serve button, Game Selector.
  Only Hockey/Soccer is playable; START is disabled for the other games.
- The scorer strips are not controls: their knobs simply follow the score.
- Slide levers are decoration: their knobs show the paddle positions. (v2.0 had draggable
  levers; mouse/touch control could come back later, on the TV screen itself.)
- Sound: square-wave beeps from the Web Audio API (paddle 600 Hz, top/bottom board 500 Hz,
  end board 300 Hz, goal 900 Hz, win 1200 Hz) and a quiet click for switches.
- Keys, console view: Enter or G = start, Esc or M = resume.
  Game view: W/S left player, ↑/↓ right player, Space (or a click on the screen) = serve,
  P or Esc = pause, M = menu, R = restart.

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

No test suite in the repo yet. What has worked (WSL, with Chrome installed on Windows):
- Screenshots: run Windows `chrome.exe --headless=new --screenshot=... --window-size=1400,1000`
  on a `file:///C:/...` URL, writing to the Windows temp folder.
- Logic checks: a test page loads `index.html` in an iframe (Chrome needs
  `--allow-file-access-from-files`), drives it with `contentWindow.eval(...)` and clicks, and
  prints PASS/FAIL into the page, read back with `--dump-dom --virtual-time-budget=20000`.
- Headless Chrome barely advances `requestAnimationFrame`, CSS animations or transitions under
  virtual time, so step the game by calling `update()` directly, and expect screenshots to show
  animations and transitions half-finished.
- When reading canvas pixels, check alpha too: the cleared canvas is transparent, so faint glow
  pixels read as red=255 with tiny alpha.

Always also play it in a real browser: feel matters more than numbers in this project.

## The real console: Unisonic Tournament 1000 (1977)

From the user's photos of the actual unit. One-piece console: speaker grilles on both sides, a
control panel in the middle, and a **slide lever** for each player built into the left and right
corners (no separate controllers).

Top row of the panel, left to right:

| Control | Type | Positions | Virtual version |
|---------|------|-----------|-----------------|
| Reset | push button | n/a | Starts a new game (score to 0) |
| Size | toggle | Pro / Am | Paddle size: Pro = small, Am = large |
| Speed | toggle | Pro / Am | Puck speed: Pro = fast, Am = slow |
| Angle | toggle | Pro / Am | Deflection angles: Pro = more and steeper, Am = fewer |
| Power | toggle | On / Off | Turns the "TV" on and off |
| Serve | toggle + button | Auto / Manual | Auto serves by itself; Manual waits for the Serve button |

Middle of the panel:
- **Game Selector**: a vertical slider with 4 positions: Tennis/Table Tennis, Hockey/Soccer,
  Squash, Practice. Hockey is the one built so far.
- **Left Team Scorer** (blue, 1–15, "win") and **Right Team Scorer** (yellow, 1–15, "win"):
  manual sliders players moved by hand to keep score. **Decision: not needed in the virtual
  console**, because the game keeps score on screen.

Notes:
- Player controls are slide levers, so the lever *position* sets the paddle position directly.
  A mouse or touch drag can copy that exactly, with keyboard kept as an alternative.
- The game selection, Pro/Am switches and the scoring up to 15 suggest the General Instrument
  AY-3-8500 "ball-and-paddle" chip. That is likely but not confirmed.
- **Decision: games go to 15**, like the scorer strips (first to 15, no win-by-2, as on the
  original chip). This replaces "first to 9, win by 2" starting in v2.0.

## Two-player input on one computer

Browsers merge every mouse into a single pointer, so two mice cannot control two levers. Options:
- **Keyboard** for both players (W/S and ↑/↓). Works everywhere; this is the default.
- **Mouse + keyboard**: one player drags a lever, the other uses keys.
- **Touchscreen** (tablet or touch laptop): each player drags their own lever with a finger.
  Multi-touch tracks both at once.
- **Gamepads** (USB or Bluetooth controllers): the browser's Gamepad API tells each controller
  apart. An analog stick or trigger can set the paddle position directly, like the real levers.
