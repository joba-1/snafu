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

### 1-player mode (addition)

- **P** toggles between 2 players and 1 player (default: 2). Switching resets
  the score.
- The human is player 1 (left, **W A S Y**); the computer drives the right
  snake. **I J K M** are ignored.
- The computer must never crash. Each step it decides after the human's turn
  for that step is known, and:
  1. Considers only moves into free cells that are not the human's next cell
     (no head-on collisions), never reversing.
  2. Flood-fills the free region behind each move and drops moves into
     pockets: a move must keep the largest region, or at least 75% of it if
     that is still over 400 cells.
  3. If its region is walled off from the human, it fills it as tightly as
     possible by hugging occupied cells (preferring straight ahead).
  4. Otherwise it picks the move with the most territory: cells it reaches
     strictly before the human (breadth-first distances from both heads).
     It prefers going straight among equally good moves.
  5. With 8% chance per step it instead turns at random among moves with at
     least 90% of the best territory (and more than 300 cells), so it is not
     completely predictable.
- If the computer is ever completely trapped, it crashes and the human wins
  ("YOU BEAT THE COMPUTER!"). In 1,000 simulated rounds at speed 9 against a
  random and a space-seeking bot, with and without obstacles, this never
  happened.
- Result box in 1-player mode: "YOU CRASHED!" with the number of steps the
  human lasted and the best of the session (reset by **ESC** or **P**).

### Obstacles

- **O** cycles through: none, dots, walls, dots plus walls (default: dots plus
  walls).
- Dots: 36 single pixels.
- Walls: 14 straight segments, horizontal 4–14 pixels or vertical 2–7 pixels.
- No obstacles within ±13 pixels horizontally and ±7 vertically of either
  start point.

### Round flow

1. Title screen with controls, number of players, speed and obstacle setting;
   **P**, **1–9** and **O** change the settings, **SPACE** starts.
2. On **SPACE**, a new board is drawn and the two start dots blink for one
   second (the "short delay"). Direction keys pressed during this time are
   already taken.
3. Play until a crash.
4. The crash point blinks for one second; keys other than **ESC** are ignored.
5. The result box shows the winner (or draw), the running score, and the
   current settings. **P**, **1–9** and **O** can be changed here; **SPACE**
   starts the next round.

### Additions

- Running score per session; **ESC** returns to the title screen and resets
  it.
- The result box is placed at the top, middle or bottom, wherever it hides the
  fewest snake pixels and never the crash point.
- Up to three key presses are buffered per player, so quick double turns work
  at high speed.
- Number of players, speed and obstacle settings are remembered in the
  browser's local storage.
