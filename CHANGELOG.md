# Changelog

Each version is saved in full in `versions/`.

## v2.1 — 2026-12-11 — Console menu, then a full-window game

Snapshot: `versions/hockey-v2.1.html`

v2.0 showed the TV and console together, which made the game screen too small to play well.
v2.0 is kept as a reference design.

- **Console view (first screen):** the console fills the window. Set the switches, pick a
  game, then press START (or Enter). A hint line explains what to do and why START is greyed out
  when a game that isn't built yet is selected.
- **Game view:** the TV fills the window (4:3, as large as fits), with PAUSE (P) and MENU (M)
  buttons in a slim bar.
- **MENU** pauses the game and returns to the console. Size, Speed, Angle and Serve changes apply
  on RESUME (Esc), after a one-second "GET READY". Changing the game, turning Power off or
  pressing Reset ends the paused game. START then becomes NEW GAME.
- Manual serve: the TV says which player should press Space, and clicking the screen also serves.
- Reset on the console starts a new game. START turns Power on if it was off.
- The slide levers are now just decoration showing the paddle positions (no dragging),
  because they are hidden while playing. The F "big screen" key is gone; it isn't needed any more.
- At game over: R plays again, M goes to the menu.

**Tested:** 26 automated checks in headless Chrome covering the whole flow, plus screenshots of both views.

## v2.0 — 2026-12-11 — Virtual Unisonic Tournament 1000

Snapshot: `versions/hockey-v2.0.html`

The game now runs inside a drawing of the real console (from photos of the user's unit), with
a TV above it.

**Console**
- Built entirely in HTML/CSS: grey case, speaker grilles, raised black control panel,
  "Tournament 1000 by Unisonic" plate, scorer strips, game selector and slide levers.
- Working controls: Reset, Size, Speed, Angle, Power, Serve Auto/Manual and the Serve button,
  plus the Game Selector. Clicking a switch flips it, with a small click sound.
- Slide levers can be dragged with the mouse or a finger to set the paddle position, like the
  real levers. Their knobs also follow the paddles when the keyboard is used.
- The scorer strips' knobs follow the score automatically (on the real console they were moved by hand).
- Tennis, Squash and Practice show "Coming soon" on the TV.

**TV**
- CRT look: rounded screen, scanlines, curved-glass shading, soft phosphor glow and a power LED.
- Turning Power off collapses the picture to a line, like an old TV. Turning it on starts a new game.
- F switches to "big screen" mode (console hidden, TV fills the window).

**Game changes**
- First to 15 wins (was first to 9, win by 2), matching the console's scorer strips.
- Every game starts with a serve instead of a puck already moving.
- Size: Pro = 60 px paddles, Am = 100 px. Speed: Pro = 12, Am = 8 (was 8.4 to 9).
- Angle: Am bounces at 2 fixed angles, Pro at 4 (two of them steep), instead of any angle.
- Keys: Space = serve, R or G = reset. Q (quit) was removed; use the Power switch.

**Tested:** 20 automated checks in headless Chrome (switches, scoring, winning on either side,
manual serve, pause, power, game selector, levers, keyboard), plus screenshots.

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
