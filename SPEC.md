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
- Snakes move at constant speed and change direction on key presses. The
  speed on screen is the same horizontally and vertically.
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
- Speed: tick interval = 180 ms × (14/180)^((speed−1)/8), i.e. about 5.5 ticks
  per second at 1 and about 70 at 9. Default speed is 5.
- A horizontal step takes one tick, a vertical step two, because a pixel is
  twice as tall as it is wide: the snakes move equally fast on screen in all
  directions, as in the original. A snake steps once its direction's number
  of ticks has passed since its last step; turning in between does not
  restart the count, so turning from vertical to horizontal halfway through
  a vertical step moves at once.
- At most one buffered turn is taken per step, so a quick double turn is not
  lost while a vertical step is pending.

### 1-player mode (addition)

- **P** toggles between 2 players and 1 player (default: 2). Switching resets
  the score.
- The human is player 1 (left, **W A S Y**); the computer drives the right
  snake. **I J K M** are ignored.
- The computer should never crash. It decides every tick, after the human's
  turn for that tick is known. If it picks a vertical step that is not due
  yet, it waits and decides again on the next tick with fresh information.
  It:
  1. Considers only moves into free cells the human cannot reach first or at
     the same time (no head-on collisions): for a step landing this tick,
     the human's next cell; for one landing next tick, also every cell the
     human's following step may reach. It never reverses.
  2. Flood-fills the free region behind each move (cells the human may reach
     first counted as occupied) and drops moves into pockets: a move must
     keep the largest region, or at least 75% of it if that is still over
     400 cells.
  3. If its region is walled off from the human, it fills it as tightly as
     possible by hugging occupied cells, preferring vertical steps (they
     last two ticks), then straight ahead.
  4. Otherwise it picks the move with the most territory: cells it reaches
     strictly before the human, by arrival time in ticks, without passing
     through cells the human reaches first. A human stepping this tick
     starts from its next cell, otherwise from its head in any direction.
     It prefers going straight among equally good moves.
  5. With 8% chance per tick it instead turns at random among moves with at
     least 90% of the best territory (and more than 300 cells), so it is not
     completely predictable.
- If the computer is ever completely trapped, it crashes and the human wins
  ("YOU BEAT THE COMPUTER!"). With equal step times in all directions, this
  never happened in 1,000 simulated rounds against a random and a
  space-seeking bot, with and without obstacles. Since vertical steps take
  two ticks it does happen: in 1,000 such rounds the computer crashed in
  7 of 500 against the random bot and 17 of 500 against the space-seeking
  bot. The computer moves by exactly the same rules as a human player; but
  any snake running sideways (one tick per step) now covers ground twice as
  fast as one moving vertically (two ticks per step), so a human can cut
  off the computer while it heads up or down, which its one-move lookahead
  does not always see coming. A beatable computer is fine.
- Result box in 1-player mode: "YOU CRASHED!" with the number of steps the
  human lasted, counted in ticks (horizontal steps), and the best of the
  session (reset by **ESC** or **P**).

### Obstacles

- **O** cycles through: none, dots, walls, dots plus walls (default: dots plus
  walls).
- Dots: 36 single pixels.
- Walls: 14 straight segments, horizontal 4–14 pixels or vertical 2–7 pixels.
- No obstacles within ±13 pixels horizontally and ±7 vertically of either
  start point.

### Round flow

1. Title screen with controls, number of players, speed and obstacle setting;
   **P**, **1–9** and **O** change the settings, **C** changes the steering
   keys, **SPACE** starts.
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
- Steering keys can be changed: **C** on the title screen opens a key
  screen. In 2-player mode it first asks for the player (**1** or **2**);
  in 1-player mode it goes straight to player 1. It then asks for up, down,
  left and right in turn and shows the keys chosen so far as a cross.
  - Keys are stored by physical position (`e.code`), with a name in the
    screen font: the typed character where the font has it (Ä, Ö and Ü were
    added for German keyboards), arrow glyphs for the arrow keys, `NUM…` for
    the numpad, otherwise the shortened key code (e.g. `LSHIFT`), at most
    6 characters.
  - Refused with a message: SPACE, a key chosen earlier in the same round of
    choosing, a key of the other player. ESC cancels and keeps the old keys;
    BACKSPACE restores the defaults for both players. Function keys are left
    to the browser.
  - The keys are shown on the title screen and in the caption below the
    monitor. In the result box, a steering key that is also a menu key (for
    example numpad 2 as speed 2) does nothing, so a player still steering
    after a crash does not change the settings.
- Number of players, speed, obstacle settings and steering keys are
  remembered in the browser's local storage.
