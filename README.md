# SNAFU

A two-player snake duel with the look and feel of a TRS-80 Model III game.
It is a single self-contained file: open `index.html` in any browser.

## Look

- The screen is the Model III's 128×48 block-graphics grid, one colour of
  white phosphor on black, as on the original.
- Text uses a 5×7 dot font in the 64×16 text grid.
- The result box is drawn with TRS-80 graphics characters 128–191.
- Scanlines and a slight glow give it a monitor feel.

## How it plays

- The whole screen has a white frame. Each player starts as one dot near the
  middle of their half, pointing in a random direction.
- **W A S Y** steers player 1 and **I J K M** steers player 2. On a US keyboard
  player 1's lower key is Z, because the game reads key positions, not letters.
- Snakes move at a constant speed and grow with every step; the tail never
  disappears.
- Crashing into the frame, a dot, a wall or any snake ends the round, and the
  other player is shown as the winner. If both crash in the same step, it's a
  draw.
- Turning back the way you came runs into your own body and kills you.
- **1–9** sets the speed, from about 5 steps per second (kid speed) to about 70
  (you can't react before the first obstacle).
- **O** cycles the obstacles: none, dots, walls, or dots plus walls. Walls are
  short and straight, and the area around each start point stays clear.
- **SPACE** starts a new round. After pressing it, the start dots blink for one
  second before the snakes move.
- **ESC** goes back to the title screen and resets the score.

## Extras beyond the original

- The crash point blinks for one second before the result box appears.
- The result box shows a running score, and sits at the top, middle or bottom
  of the screen so it hides as little of the snakes as possible.
- Up to three key presses are buffered per player, so quick double turns still
  work at speed 9.
- Speed and obstacle settings are remembered in the browser.

See [SPEC.md](SPEC.md) for the original game description and the changes made
to it.
