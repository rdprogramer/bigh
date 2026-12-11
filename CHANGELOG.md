# Changelog

Each version is saved in full in `versions/`.

## v1.1 — 2026-12-11 — Smoother play and pause

Snapshot: `versions/hockey-v1.1.html`

**Smoothness**
- Game loop now uses `requestAnimationFrame` with a fixed 60 Hz simulation and interpolated drawing,
  instead of `setInterval`. Motion is smooth on 60/120/144 Hz screens and the game runs at the same
  speed on all of them.
- Paddles read held keys every tick. Before, pressing W then S and letting go of S stopped the paddle
  even though W was still held.
- The puck is pushed back out of the boards when it bounces, so it can no longer get stuck
  jittering inside a wall.
- Goalies only bounce the puck when it is moving toward them (no double hits).
- Both players' paddles now move at the same speed (12). In v1.0 the right player was 60% faster
  (18.4 vs 11.5), a joke setting from the original that rigged the game for the right player.

**Features**
- Pause: P or Esc, or the on-screen PAUSE button. Pausing also freezes the after-goal serve timer.
- The game pauses on its own when the window loses focus.
- Canvas scales to fit the browser window.

**Bug fixes**
- The win check ran only when the right player scored, so the left player could never win.
- Q (Quit) showed "Thanks for playing!" for one frame and then went back to the Game Over screen.
- Arrow keys scrolled the page.
- Keys failed with Caps Lock on.
- Sound could stay silent because the browser starts audio suspended; it is now unlocked on the
  first key press or click.
- The Game Over screen now shows the final score.

## v1.0 — Original (Gemini)

Snapshot: `versions/hockey-v1.0.html`. The last version from GitHub before work with Claude began.
