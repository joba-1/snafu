# SNAFU – Specification

## Original game

Remembered from a game written in assembler on a Tandy TRS-80 (probably a
Model III):

- 2 players.
- The whole screen is framed with a white line.
- Optionally some dots or straight, not too long walls are drawn, except in
  the region where the players start.
- Each player controls a snake with the keyboard: player 1 with **W A S Y**,
  player 2 with **I J K M**.
- Snakes start as a dot near the center of the player's side, in a random
  direction.
- Snakes move at constant speed and change direction on key presses.
- Snakes grow with each step and never vanish at the tail.
- The game is over as soon as one player crashes into anything: frame, dots,
  wall lines or snakes. The other player is displayed as the winner.
- Pressing **SPACE** starts a new round after a short delay.
- Snake speed is configurable by typing a number from **1** (kid speed) to
  **9** (hard to react before the first obstacle).
- Goal: the same look and feel.

## Implementation decisions and changes

### Screen

- 128×48 graphics pixels (the Model III's 2×3 block-graphics cells on a 64×16
  character screen), white phosphor on black, 4:3 aspect, so each pixel is
  twice as tall as it is wide.
- Text is drawn in a 5×7 dot font on the 64×16 character grid; text overwrites
  the graphics cells beneath it, as on the real machine.
- Box borders use TRS-80 graphics characters 128–191.
- Scanlines and a slight glow simulate the monitor.
- Delivered as a single HTML file that runs in a browser.

### Rules and controls

- Keys are read by physical position, so **W A S Y** works on QWERTZ and the
  same keys (**W A S Z**) on QWERTY.
- Start points: (32, 24) for player 1 and (95, 24) for player 2.
- Reversing is not blocked: turning back runs into your own body and kills
  you.
- If both snakes crash in the same step (including head-on into the same
  cell), the round is a draw and no one scores.
- Speed: step interval = 180 ms × (14/180)^((speed−1)/8), i.e. about 5.5 steps
  per second at 1 and about 70 at 9. Default speed is 5.

### Obstacles

- **O** cycles through: none, dots, walls, dots plus walls (default: dots plus
  walls).
- Dots: 36 single pixels.
- Walls: 14 straight segments, horizontal 4–14 pixels or vertical 2–7 pixels.
- No obstacles within ±13 pixels horizontally and ±7 vertically of either
  start point.

### Round flow

1. Title screen with controls, speed and obstacle setting; **1–9** and **O**
   change the settings, **SPACE** starts.
2. On **SPACE**, a new board is drawn and the two start dots blink for one
   second (the "short delay"). Direction keys pressed during this time are
   already taken.
3. Play until a crash.
4. The crash point blinks for one second; keys other than **ESC** are ignored.
5. The result box shows the winner (or draw), the running score, and the
   current settings. **1–9** and **O** can be changed here; **SPACE** starts
   the next round.

### Additions

- Running score per session; **ESC** returns to the title screen and resets
  it.
- The result box is placed at the top, middle or bottom, wherever it hides the
  fewest snake pixels and never the crash point.
- Up to three key presses are buffered per player, so quick double turns work
  at high speed.
- Speed and obstacle settings are remembered in the browser's local storage.
